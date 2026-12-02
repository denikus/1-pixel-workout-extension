<script>
  import { onMount } from 'svelte';

  const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;

  // Classes for the workout types this version knows. A type the site adds
  // later gets PLAIN_WORKOUT_CLASS, so older versions still show its button.
  const WORKOUT_CLASSES = {
    strength: 'btn-strength overflow-hidden text-orange-800 bg-orange-200 shadow-[0_6px_20px_theme(colors.orange.200/45%),inset_0_1px_0_rgba(255,255,255,0.5)] hover:scale-[1.04] hover:shadow-[0_10px_32px_theme(colors.orange.200/60%),inset_0_1px_0_rgba(255,255,255,0.5)]',
    stretch: 'btn-stretch overflow-hidden text-teal-800 bg-teal-300 shadow-[0_6px_20px_theme(colors.teal.300/45%),inset_0_1px_0_rgba(255,255,255,0.5)] hover:shadow-[0_10px_32px_theme(colors.teal.300/60%)]',
    balanced: 'btn-balance overflow-hidden text-white bg-[#f87171] shadow-[0_6px_20px_#f8717173,inset_0_1px_0_rgba(255,255,255,0.5)] hover:shadow-[0_10px_32px_#f8717199]',
    posture: 'btn-posture overflow-hidden text-[#1a1025] bg-gradient-to-r from-orange-300 via-rose-300 to-pink-400 shadow-[0_6px_20px_rgba(244,114,182,0.45),inset_0_1px_0_rgba(255,255,255,0.5)] hover:scale-[1.04] hover:shadow-[0_10px_32px_rgba(244,114,182,0.6),inset_0_1px_0_rgba(255,255,255,0.5)]'
  };
  const PLAIN_WORKOUT_CLASS = 'text-[#1a1025] bg-white shadow-[0_6px_20px_rgba(26,16,37,0.08)] hover:scale-[1.04]';

  // The buttons before /extension/home answers, or when it can't be reached.
  const DEFAULT_WORKOUTS = [
    { type: 'strength', label: 'Strength', emoji: '💪', hint: "Push-ups, squats, planks. You'll feel it tomorrow. 🔋" },
    { type: 'stretch', label: 'Stretch', emoji: '🤸', hint: 'Mobility and tension relief. No sweat, literally. 🧘' },
    { type: 'balanced', label: 'Balanced', emoji: '⚖️', hint: 'A little strength, a little mobility. Good for any moment. ✨' },
    { type: 'posture', label: 'Posture', emoji: '🦐', hint: 'Open up your chest and shoulders. Undo the slouch. 🦐' }
  ];

  let originalUrl = '#';
  let wasIntercepted = false;
  let isSignedIn = false;
  let authLoaded = false;
  // Whether this guest has met Marti on the site. Until they have, the page
  // shows only the journey screen: start the onboarding, or skip.
  let onboardingSeen = true;
  // Remembered once seen, so the workout buttons show at once on later visits
  // instead of waiting for the site.
  let onboardingSeenCached = false;
  let base_workout_url;
  // /extension/home: workout buttons, challenges and the crew's weekly
  // scoreboard. The last signed-in answer is kept in chrome.storage.local and
  // shown until the fresh one arrives, so the cards don't pop in.
  let home = null;

  $: showJourney = authLoaded && !isSignedIn && !onboardingSeen;
  $: showContent = authLoaded || onboardingSeenCached;
  $: workouts = (Array.isArray(home?.workouts) && home.workouts.length ? home.workouts : DEFAULT_WORKOUTS)
    .filter((workout) => workout && workout.type && workout.label);
  $: challenges = isSignedIn && Array.isArray(home?.challenges) ? home.challenges.filter((challenge) => challenge?.id) : [];
  $: crew = isSignedIn && Array.isArray(home?.crew?.members) && home.crew.members.length ? home.crew : null;
  // "Or a quick workout" only reads right after a challenge's "Do today's" button.
  $: hasDueChallenge = challenges.some((challenge) => challenge.state === 'due');
  // Like the site's finish slide: the user's place with one above and one below
  // (three places, clamped at the top and bottom of the table). Members who
  // share a place share a row.
  $: crewPlaces = crew ? placesAroundMe(crew.members) : [];
  // Place changes show only once someone has actually moved this week.
  $: showChanges = Boolean(crew?.changes_label) && crew.members.some((member) => member?.place_change);
  // Mars users and guests grow a base; a user without Mars gets the plain headline.
  $: marsHeadline = home?.user?.gamification !== false;
  // Levels from the site's finish slide. The user's level sits in the strip at
  // the top; the crew's sits in the scoreboard header, or in the strip when
  // there's no scoreboard to show. Hidden while the site doesn't send `levels`.
  $: myMeter = isSignedIn ? levelMeter(home?.levels?.me, 'me') : null;
  $: crewMeter = isSignedIn ? levelMeter(home?.levels?.crew, 'crew') : null;
  $: topMeters = [myMeter, crew ? null : crewMeter].filter(Boolean);

  onMount(() => {
    init();
    // A guest may sign in on the site in another tab ("Already have a base on
    // Mars?"). When they come back, ask the site again, so the page switches to
    // their challenges and buttons without waiting for the next interruption.
    const onVisible = () => {
      if (document.visibilityState === 'visible' && authLoaded && !isSignedIn) refreshHome();
    };
    document.addEventListener('visibilitychange', onVisible);
    return () => document.removeEventListener('visibilitychange', onVisible);
  });

  async function init() {
    chrome.storage.local.get(['onboardingSeen', 'extensionHome'], (result) => {
      onboardingSeenCached = result?.onboardingSeen === true;
      if (!authLoaded && result?.extensionHome?.authenticated) {
        home = result.extensionHome;
        isSignedIn = true;
      }
    });

    const urlParams = new URLSearchParams(window.location.search);
    const encodedUrl = urlParams.get('original');

    if (encodedUrl) {
      originalUrl = decodeURIComponent(encodedUrl);
      wasIntercepted = true;
    }
    base_workout_url = `${API_BASE_URL}/workouts/roulette?source=extension${wasIntercepted ? '&intercepted=true' : ''}`;
    if (wasIntercepted) {
      chrome.storage.local.set({ originalUrl: originalUrl });
    }

    applyHome(await loadHome());
  }

  function applyHome(data) {
    home = data;
    isSignedIn = data?.authenticated === true;
    // An older server or no answer at all: count the onboarding as seen.
    onboardingSeen = isSignedIn || data?.onboarding_seen !== false;
    chrome.storage.local.set({ onboardingSeen: onboardingSeen, extensionHome: isSignedIn ? data : null });
    authLoaded = true;
  }

  // On coming back to the tab. No answer keeps the page as it is.
  async function refreshHome() {
    const data = await loadHome();
    if (data) applyHome(data);
  }

  async function fetchJson(url) {
    const res = await fetch(url, { credentials: 'include' });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json();
  }

  // /extension/home, or /auth/status on a server that doesn't have it yet.
  async function loadHome() {
    const version = chrome.runtime.getManifest().version;
    try {
      return await fetchJson(`${API_BASE_URL}/extension/home?ext=${encodeURIComponent(version)}${wasIntercepted ? '&intercepted=1' : ''}`);
    } catch {
      try {
        return await fetchJson(`${API_BASE_URL}/auth/status`);
      } catch {
        return null;
      }
    }
  }

  function isSafeUrl(url) {
    try {
      const parsed = new URL(url);
      return ['http:', 'https:'].includes(parsed.protocol);
    } catch { return false; }
  }

  // Links from the server only ever lead to the site.
  function siteUrl(url) {
    return typeof url === 'string' && url.startsWith(`${API_BASE_URL}/`) ? url : null;
  }

  function handleSkip() {
    chrome.runtime.sendMessage({action: 'startCooldown'}, () => {
      if (chrome.runtime.lastError) {
        // Message delivery failed
      }
      if (isSafeUrl(originalUrl)) {
        window.location.href = originalUrl;
      }
    });
  }

  // Leaving for a workout on the site: the background starts the workout
  // cooldown and counts the interruption first.
  function goToWorkout(url) {
    if (!url) return;
    chrome.runtime.sendMessage({action: 'startWorkout'}, () => {
      if (chrome.runtime.lastError) {
        // Message delivery failed
      }
      window.location.href = url;
    });
  }

  // The site may still send "Go Strength"; the compact tiles show "Strength".
  function shortLabel(label) {
    return String(label).replace(/^Go\s+/i, '');
  }

  function workoutUrl(workout) {
    return siteUrl(workout.url) || `${base_workout_url}&workout_type=${encodeURIComponent(workout.type)}`;
  }

  // Straight to Marti's onboarding on the site. It keeps source/intercepted, so
  // the onboarding workout can offer "Continue browsing".
  function handleStartJourney() {
    goToWorkout(
      siteUrl(home?.links?.onboarding) ||
        `${API_BASE_URL}/onboarding?source=extension${wasIntercepted ? '&intercepted=true' : ''}`
    );
  }

  function handleDashboardWorkout() {
    goToWorkout(siteUrl(home?.links?.dashboard) || `${API_BASE_URL}/dashboard`);
  }

  // One meter of the status bar, or null when the site sent nothing usable.
  // `levels.me` / `levels.crew`: { number, title, into, span, to_next, top },
  // the crew's with its `name` (the site's Level::Progress).
  const PIXELS = 20;
  function levelMeter(level, kind) {
    if (!level || !(level.number > 0)) return null;
    const top = level.top === true || !(level.span > 0);
    const lit = top ? PIXELS : Math.min(PIXELS, Math.max(0, Math.floor(((level.into || 0) * PIXELS) / level.span)));
    const owner = kind === 'crew' ? `${level.name || 'Crew'} · Crew level` : 'Your level';
    return {
      kind,
      number: level.number,
      lit,
      // The tooltip: who and which level, then how far to the next one.
      lines: [
        `${owner} ${level.number}${level.title ? ` · ${level.title}` : ''}`,
        top ? 'Top level for now' : `${Math.max(0, level.to_next || 0).toLocaleString()} m² to the next level`
      ]
    };
  }

  // Members come in rank order; those with the same `place` (same m²) share a row.
  function placesAroundMe(members) {
    const places = [];
    for (const member of members) {
      if (!member) continue;
      const place = member.place ?? member.rank;
      const last = places[places.length - 1];
      if (last && last.place === place) last.members.push(member);
      else places.push({ place, m2: member.m2, members: [member] });
    }
    // The user leads their own row: "You & 2 others".
    for (const group of places) group.members.sort((a, b) => Number(Boolean(b.me)) - Number(Boolean(a.me)));
    const mine = places.findIndex((group) => group.members.some((member) => member.me));
    if (mine < 0) return places.slice(0, 3);
    const start = Math.max(0, Math.min(mine - 1, places.length - 3));
    return places.slice(start, start + 3);
  }

  // A row's "+N" only when everyone in it gained the same; otherwise it's in each tooltip.
  function groupGained(group) {
    const gains = new Set(group.members.map((member) => member.gained || 0));
    return gains.size === 1 ? [...gains][0] : 0;
  }

  function changeText(change) {
    if (change > 0) return `Up ${change} ${change === 1 ? 'place' : 'places'} this week`;
    if (change < 0) return `Down ${-change} ${change === -1 ? 'place' : 'places'} this week`;
    return 'Same place this week';
  }

  function memberLines(member, group, withChange) {
    return [
      `${member.name}${member.me ? ' (you)' : ''}`,
      member.last_active_label ? `Last workout: ${member.last_active_label}` : '',
      group.members.length > 1 && member.gained > 0 ? `+${member.gained} m²` : '',
      withChange ? changeText(member.place_change) : ''
    ].filter(Boolean);
  }

  // "Next: Tomorrow · Squat 50 s"
  function nextText(next) {
    if (!next?.summary) return '';
    return next.date_label ? `Next: ${next.date_label} · ${next.summary}` : `Next: ${next.summary}`;
  }
</script>

<!-- A level: icon, number and pixel bar; who, title and m² to go in the tooltip.
     The inner span takes focus, so keyboard users get the tooltip too. -->
{#snippet levelBar(meter, extra)}
  <div class="tooltip tooltip-bottom tip-rich flex min-w-0 {extra}">
    <div class="tooltip-content">{#each meter.lines as line}<div>{line}</div>{/each}</div>
    <!-- svelte-ignore a11y_no_noninteractive_tabindex -->
    <span
      tabindex="0"
      role="img"
      aria-label={meter.lines.join(', ')}
      class="flex min-w-0 flex-1 items-center gap-2 rounded-lg outline-none focus-visible:ring-2 focus-visible:ring-[#9089fc]"
    >
      {#if meter.kind === 'crew'}
        <svg class="size-4 shrink-0 text-[#6b6390]" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><circle cx="9" cy="8" r="3.5"/><circle cx="17" cy="9" r="2.5"/><path d="M2.5 20a6.5 6.5 0 0 1 13 0M15 14.5a5 5 0 0 1 6.5 5.5"/></svg>
      {:else}
        <svg class="size-4 shrink-0 text-[#6b6390]" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="8" r="4"/><path d="M4 21a8 8 0 0 1 16 0"/></svg>
      {/if}
      <span class="text-sm font-bold text-[#4f7d1f] tabular-nums">{meter.number}</span>
      <span class="grid flex-1 grid-cols-20 gap-0.5">
        {#each { length: PIXELS } as _, i}
          <span class="h-2 rounded-xs {i < meter.lit ? 'bg-[#4f7d1f]' : 'bg-[#1a1025]/8'}"></span>
        {/each}
      </span>
    </span>
  </div>
{/snippet}

<!-- overflow-x-clip: the edge tiles' hidden hints reach past the window. -->
<div class="relative bg-[#f0eef8] min-h-screen flex flex-col overflow-x-clip">
  <div class="absolute inset-x-0 -top-40 -z-10 transform-gpu overflow-hidden blur-3xl sm:-top-80" aria-hidden="true">
    <div class="relative left-[calc(50%-11rem)] aspect-[1155/678] w-[36.125rem] -translate-x-1/2 rotate-[30deg] bg-gradient-to-tr from-[#ff80b5] to-[#9089fc] opacity-30 sm:left-[calc(50%-30rem)] sm:w-[72.1875rem]" style="clip-path: polygon(74.1% 44.1%, 100% 61.6%, 97.5% 26.9%, 85.5% 0.1%, 80.7% 2%, 72.5% 32.5%, 60.2% 62.4%, 52.4% 68.1%, 47.5% 58.3%, 45.2% 34.5%, 27.5% 76.7%, 0.1% 64.9%, 17.9% 100%, 27.6% 76.8%, 76.1% 97.7%, 74.1% 44.1%)"></div>
  </div>

  <div class="flex-1 flex flex-col items-center justify-center px-5 {showJourney ? 'gap-7 py-10' : 'gap-4 py-6'}" style="font-family: 'Bricolage Grotesque', sans-serif;">
    {#if showJourney}
    <span class="text-[64px] leading-none" aria-hidden="true">🪐</span>
    <h1 class="text-[clamp(28px,5vw,48px)] font-extrabold text-center leading-[1.15] bg-gradient-to-r from-orange-400 via-rose-400 to-fuchsia-500 bg-clip-text text-transparent">Got a minute<br>for Mars?</h1>
    <p class="max-w-md text-center text-lg font-semibold leading-snug text-[#6b6390]">
      Marti is building a base on Mars. Do a 1-minute workout together and earn your first m² of land.
    </p>
    <button
      type="button"
      on:click={handleStartJourney}
      class="btn-journey relative px-14 py-[18px] border-0 rounded-2xl text-lg font-bold cursor-pointer outline-none flex items-center gap-2 text-[#1a1025] min-w-[300px] justify-center transition-[transform,box-shadow] duration-[120ms] active:scale-95 bg-gradient-to-r from-orange-300 via-rose-300 to-pink-400 shadow-[0_6px_20px_rgba(244,114,182,0.45),inset_0_1px_0_rgba(255,255,255,0.5)] hover:scale-[1.04] hover:shadow-[0_10px_32px_rgba(244,114,182,0.6),inset_0_1px_0_rgba(255,255,255,0.5)]"
    >
      <span class="emoji inline-block text-2xl leading-none transition-transform duration-200">🚀</span>
      Start your space journey
    </button>
    <!-- A guest here may already have an account and just not be signed in.
         The sign-in opens in a new tab; coming back refreshes the page. -->
    <p class="-mt-2 text-[15px] font-semibold text-[#9991b8]">
      Already have a base on Mars?
      <a
        href={siteUrl(home?.links?.sign_in) || `${API_BASE_URL}/users/sign_in`}
        target="_blank"
        rel="noopener noreferrer"
        class="text-[#7c6fb0] transition-colors duration-200 hover:text-[#1a1025] underline decoration-dotted underline-offset-2"
      >Sign in</a>
    </p>
    {:else}
    <!-- Hidden (not removed) until we know the guest has met Marti, so a new guest
         doesn't see the workout buttons flash before the journey screen. -->
    <div class="contents" class:invisible={!showContent}>
    {#if topMeters.length}
    <section
      class="relative z-20 grid w-full max-w-[600px] rounded-2xl bg-white/85 shadow-[0_6px_20px_rgba(26,16,37,0.06)] {topMeters.length > 1 ? 'grid-cols-2' : ''}"
      aria-label="Levels"
    >
      {#each topMeters as meter, index (meter.kind)}
        {@render levelBar(meter, `px-4 py-2.5 ${index ? 'border-l border-[#1a1025]/8' : ''}`)}
      {/each}
    </section>
    {/if}

    <h1 class="text-[clamp(26px,5vw,38px)] font-extrabold text-center leading-[1.15] text-balance sm:whitespace-nowrap bg-gradient-to-r from-orange-400 via-rose-400 to-fuchsia-500 bg-clip-text text-transparent">
      {marsHeadline ? 'Got a minute for Mars?' : 'Got a minute for your health?'}
    </h1>

    {#if challenges.length}
    <section class="w-full max-w-[600px] flex flex-col gap-3" aria-label="Your challenges">
      {#each challenges as challenge (challenge.id)}
        {#if challenge.state === 'done'}
        <!-- Today's part is done: one slim line, the crew's progress, and a link. -->
        <div class="rounded-2xl bg-white/85 px-5 py-3 flex items-center gap-3 shadow-[0_6px_20px_rgba(26,16,37,0.06)]">
          <div class="flex-1 min-w-0">
            <p class="truncate text-[15px] font-semibold text-emerald-700">
              ✅ <span class="text-[#1a1025]">{challenge.name}</span> · done for today
            </p>
            {#if challenge.crew_today?.label}<p class="text-xs font-semibold text-[#9991b8]">{challenge.crew_today.label}</p>{/if}
          </div>
          {#if siteUrl(challenge.url)}
            <a
              href={siteUrl(challenge.url)}
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 text-sm font-semibold text-[#7c6fb0] underline decoration-dotted underline-offset-2 hover:text-[#1a1025]"
            >More info</a>
          {/if}
        </div>
        {:else}
        <div class="rounded-2xl bg-white/85 px-5 py-4 flex flex-wrap items-center gap-4 shadow-[0_6px_20px_rgba(26,16,37,0.06)]">
          <div class="flex-1 min-w-[200px]">
            <p class="text-xs font-bold uppercase tracking-wide text-[#9991b8]">
              {challenge.day_label || ''}{challenge.kind === 'crew' ? ' · Crew challenge' : ''}
            </p>
            <h2 class="text-xl font-extrabold text-[#1a1025] leading-tight">{challenge.name}</h2>
            {#if challenge.state === 'due' && challenge.today?.summary}
              <p class="mt-1 text-[15px] font-semibold text-[#6b6390]">{challenge.today.summary}</p>
            {:else if challenge.state === 'rest'}
              <p class="mt-1 text-[15px] font-semibold text-[#6b6390]">😴 Rest day</p>
              {#if challenge.next}<p class="text-sm text-[#6b6390]">{nextText(challenge.next)}</p>{/if}
            {:else if challenge.next}
              <p class="mt-1 text-sm text-[#6b6390]">{nextText(challenge.next)}</p>
            {/if}
            <p class="mt-1.5 flex flex-wrap gap-x-3 text-xs font-semibold text-[#9991b8]">
              {#if challenge.progress}<span>{challenge.progress.done} of {challenge.progress.planned} workouts</span>{/if}
              {#if challenge.streak > 0}<span>🔥 {challenge.streak}</span>{/if}
              {#if challenge.crew_today?.label}<span>{challenge.crew_today.label}</span>{/if}
            </p>
          </div>
          {#if challenge.state === 'due' && siteUrl(challenge.workout_url)}
            <button
              type="button"
              on:click={() => goToWorkout(siteUrl(challenge.workout_url))}
              class="px-6 py-3 border-0 rounded-xl text-base font-bold cursor-pointer flex items-center gap-2 text-white bg-gradient-to-r from-orange-400 via-rose-400 to-fuchsia-500 shadow-[0_6px_20px_rgba(244,114,182,0.4)] transition-transform duration-[120ms] hover:scale-[1.04] active:scale-[0.97]"
            >
              Do today's
              {#if challenge.today?.m2 > 0}<span class="rounded-full bg-white/25 px-2 py-0.5 text-xs">+{challenge.today.m2} m²</span>{/if}
            </button>
          {:else if siteUrl(challenge.url)}
            <a
              href={siteUrl(challenge.url)}
              target="_blank"
              rel="noopener noreferrer"
              class="text-sm font-semibold text-[#7c6fb0] underline decoration-dotted underline-offset-2 hover:text-[#1a1025]"
            >Open</a>
          {/if}
        </div>
        {/if}
      {/each}
    </section>
    {/if}

    {#if crew}
    <!-- z-10: the avatars' tooltips open over the workout tiles below. -->
    <section class="relative z-10 w-full max-w-[600px] rounded-2xl bg-white/85 px-5 py-3 shadow-[0_6px_20px_rgba(26,16,37,0.06)]" aria-label="Crew weekly scoreboard">
      <div class="flex flex-wrap items-center justify-between gap-x-3 gap-y-1">
        <div class="flex min-w-0 items-center gap-3">
          <h2 class="min-w-0 truncate text-lg font-extrabold text-[#1a1025]">
            {#if siteUrl(crew.url)}
              <a
                href={siteUrl(crew.url)}
                target="_blank"
                rel="noopener noreferrer"
                title="Open crew page"
                class="text-inherit no-underline decoration-dotted underline-offset-2 hover:underline"
              >{crew.emblem || ''} {crew.name}</a>
            {:else}
              {crew.emblem || ''} {crew.name}
            {/if}
          </h2>
          {#if crewMeter}{@render levelBar(crewMeter, 'w-[180px] shrink-0')}{/if}
        </div>
        {#if crew.week}
          <p class="text-xs font-semibold text-[#9991b8]">{crew.week.label} · {crew.week.total_m2} m²</p>
        {/if}
      </div>
      <ol class="mt-1">
        <!-- One row per place: `place` is shared by members with the same m², as on the site. -->
        {#each crewPlaces as group (group.place)}
          {@const first = group.members[0]}
          {@const gained = groupGained(group)}
          <!-- Each row's avatars are their own layer (isolate), and later rows paint over
               earlier ones: the row with the open tooltip rises above the rest. -->
          <li class="relative flex items-center gap-3 py-1.5 border-t border-black/5 first:border-0 hover:z-20 has-[:focus-visible]:z-20">
            <span class="w-4 text-sm text-[#9991b8] tabular-nums">{group.place}</span>
            <span class="isolate flex shrink-0 -space-x-2">
              <!-- Earlier avatars sit on top, so each change badge shows over its neighbour;
                   the hovered one rises above all for its tooltip. -->
              {#each group.members.slice(0, 5) as member, i (member.rank)}
                <span class="tooltip tooltip-bottom tip-rich rounded-full z-[var(--z)] hover:z-30 has-[:focus-visible]:z-30" style="--z: {10 - i}">
                  <span class="tooltip-content">{#each memberLines(member, group, showChanges) as line}<span class="block">{line}</span>{/each}</span>
                  <!-- svelte-ignore a11y_no_noninteractive_tabindex -->
                  <span
                    tabindex="0"
                    role="img"
                    aria-label={memberLines(member, group, showChanges).join(', ')}
                    class="relative grid size-8 place-items-center rounded-full text-sm font-semibold ring-2 ring-white outline-none focus-visible:ring-[#9089fc]"
                    style="background-color: {member.color?.bg || '#ede9fe'}; color: {member.color?.text || '#4c1d95'};"
                  >
                    {member.initial || ''}
                    {#if showChanges && member.place_change}
                      <span class="absolute -right-1.5 -bottom-1 grid h-4 min-w-4 place-items-center rounded-full px-1 text-[10px] font-bold text-white ring-2 ring-white {member.place_change > 0 ? 'bg-emerald-600' : 'bg-rose-500'}" aria-hidden="true">
                        {member.place_change > 0 ? '↑' : '↓'}{Math.abs(member.place_change)}
                      </span>
                    {/if}
                  </span>
                </span>
              {/each}
              {#if group.members.length > 5}
                <span class="tooltip tooltip-bottom tip-rich rounded-full hover:z-30 has-[:focus-visible]:z-30">
                  <span class="tooltip-content">{#each group.members.slice(5) as member}<span class="block">{member.name}</span>{/each}</span>
                  <!-- svelte-ignore a11y_no_noninteractive_tabindex -->
                  <span
                    tabindex="0"
                    role="img"
                    aria-label={group.members.slice(5).map((member) => member.name).join(', ')}
                    class="grid size-8 place-items-center rounded-full bg-[#f0eef8] text-xs font-bold text-[#6b6390] ring-2 ring-white outline-none focus-visible:ring-[#9089fc]"
                  >+{group.members.length - 5}</span>
                </span>
              {/if}
            </span>
            <p class="flex-1 min-w-0 truncate text-[15px] text-[#1a1025]">
              {#if group.members.length === 1}
                <span class="font-semibold">{first.name}</span>{#if first.me}<span class="text-[#9991b8]">{' (you)'}</span>{/if}
              {:else}
                <span class="font-semibold">{first.me ? 'You' : first.name}</span><span class="text-[#9991b8]">{' & '}</span>{#if group.members.length === 2}<span class="font-semibold">{group.members[1].name}</span>{:else}<span class="text-[#9991b8]">{group.members.length - 1} others</span>{/if}
              {/if}
            </p>
            {#if gained > 0}<span class="text-sm font-semibold text-emerald-700 tabular-nums">+{gained}</span>{/if}
            <span class="w-14 text-right font-bold text-[#1a1025] tabular-nums">{group.m2} m²</span>
          </li>
        {/each}
      </ol>
      {#if showChanges}<p class="mt-1 text-xs text-[#9991b8]">{crew.changes_label}</p>{/if}
    </section>
    {/if}

    {#if hasDueChallenge}
      <p class="-mb-2 text-sm font-semibold text-[#9991b8]">Or a quick workout</p>
    {/if}

    <div class="grid w-full max-w-[600px] grid-cols-2 gap-3 sm:grid-cols-4">
      {#each workouts as workout (workout.type)}
        <!-- The hint opens upward over the scoreboard (z-10), so the hovered tile rises above it. -->
        <div class="tooltip tooltip-top hover:z-20 has-[:focus-visible]:z-20" data-tip={workout.hint || null}>
          <button
            type="button"
            on:click={() => goToWorkout(workoutUrl(workout))}
            class="relative w-full h-full px-3 py-3 border-0 rounded-2xl text-base font-bold leading-tight cursor-pointer outline-none flex items-center justify-center gap-2 transition-[transform,box-shadow] duration-[120ms] active:scale-[0.97] {WORKOUT_CLASSES[workout.type] || PLAIN_WORKOUT_CLASS}"
          >
            {#if workout.emoji}<span class="emoji inline-block text-[22px] leading-none transition-transform duration-200">{workout.emoji}</span>{/if}
            {shortLabel(workout.label)}
          </button>
        </div>
      {/each}
    </div>

    <div class="min-h-10 flex items-start justify-center">
    {#if authLoaded}
      {#if isSignedIn}
        <p class="text-[13px] font-semibold text-[#9991b8] px-2 tracking-wide">
          Or pick your own workout on the <a
            href={siteUrl(home?.links?.dashboard) || `${API_BASE_URL}/dashboard?source=extension`}
            on:click|preventDefault={handleDashboardWorkout}
            class="text-[#7c6fb0] transition-colors duration-200 hover:text-[#1a1025] underline decoration-dotted underline-offset-2 cursor-pointer"
          >site</a>
        </p>
      {:else}
        <p class="text-center text-[13px] font-semibold text-[#9991b8] px-2 tracking-wide">
          <a
            href={siteUrl(home?.links?.sign_up) || `${API_BASE_URL}/users/sign_up`}
            target="_blank"
            rel="noopener noreferrer"
            class="text-[#7c6fb0] transition-colors duration-200 hover:text-[#1a1025] underline decoration-dotted underline-offset-2"
          >Create a free account</a> to keep your land on Mars.
          (<a
            href={siteUrl(home?.links?.sign_in) || `${API_BASE_URL}/users/sign_in`}
            target="_blank"
            rel="noopener noreferrer"
            class="text-[#7c6fb0] transition-colors duration-200 hover:text-[#1a1025] underline decoration-dotted underline-offset-2"
          >Sign in</a> if you already have one)
        </p>
      {/if}
    {/if}
    </div>
    </div>
    {/if}

    {#if wasIntercepted}
    <button
      type="button"
      on:click|preventDefault={handleSkip}
      class="px-10 py-4 rounded-xl text-[15px] font-semibold text-[#6b6b6b] bg-[#e8e8e8] border-0 cursor-pointer tracking-wide transition-colors duration-200 hover:bg-[#d4d4d4] hover:text-[#444]"
      style="font-family: 'Bricolage Grotesque', sans-serif;"
    >🙈 Skip</button>
    {/if}
  </div>

  <footer class="px-5 pb-4 text-center" style="font-family: 'Bricolage Grotesque', sans-serif;">
    <hr class="border-0 border-t border-[#d1cde0] mb-3" />
    <a
      href="/settings"
      class="inline-flex items-center gap-1.5 text-[13px] font-semibold text-[#9991b8] no-underline transition-colors duration-200 hover:text-[#1a1025]"
    >
      <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
      Settings
    </a>
  </footer>
</div>


<style>
  @import url('https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap');

  :global(html), :global(body) {
    background: #f0eef8;
    margin: 0;
  }

  /* ---- TOOLTIP ---- */
  /* daisyUI 5 colours the bubble and its tail with --tt-bg. */
  :global(.tooltip) {
    --tt-bg: white;
  }
  :global(.tooltip::before) {
    color: #1a1025;
    font-size: 18px;
    padding: 8px 14px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  }
  /* Small detail tooltips (levels, avatars): several short lines, left-aligned. */
  :global(.tip-rich > .tooltip-content) {
    max-width: none;
    white-space: nowrap;
    text-align: left;
    color: #1a1025;
    font-size: 13px;
    font-weight: 600;
    line-height: 1.4;
    padding: 6px 10px;
    border-radius: 10px;
    box-shadow: 0 6px 20px rgba(26,16,37,0.14);
  }

  /* ---- STRENGTH: shimmer ::before ---- */
  .btn-strength::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(105deg, transparent 30%, rgba(255,255,255,0.45) 50%, transparent 70%);
    transform: translateX(-100%);
    transition: none;
  }
  .btn-strength:hover::before {
    transform: translateX(100%);
    transition: transform 0.45s ease;
  }

  /* ---- ALL BUTTONS: ripple ::after ----
     Snaps to a small visible dot on press, then grows and fades on release.
     Scale instead of width/height, so it stays off layout. */
  .btn-strength::after,
  .btn-stretch::after,
  .btn-balance::after {
    content: '';
    position: absolute;
    border-radius: 50%;
    width: 200px; height: 200px;
    left: 50%; top: 50%;
    transform: translate(-50%, -50%) scale(1);
    background: rgba(255,255,255,0.3);
    opacity: 0;
    pointer-events: none;
    transition: transform 0.4s cubic-bezier(0.23, 1, 0.32, 1), opacity 0.4s ease;
  }
  .btn-strength:active::after,
  .btn-stretch:active::after,
  .btn-balance:active::after {
    transform: translate(-50%, -50%) scale(0.1);
    opacity: 1;
    transition: none;
  }

  /* ---- HOVER ANIMATIONS ---- */
  .btn-strength:hover .emoji {
    animation: clench 0.35s ease-in-out infinite alternate;
  }
  .btn-stretch:hover {
    animation: stretch-btn 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
  }
  .btn-stretch:not(:hover) {
    animation: unstretched 0.3s ease forwards;
  }
  .btn-stretch:hover .emoji {
    animation: spring-bounce 0.6s cubic-bezier(0.34, 1.8, 0.64, 1) forwards;
  }
  .btn-balance:hover {
    animation: gentle-bob 1s ease-in-out infinite;
  }
  .btn-balance:hover .emoji {
    animation: seesaw 0.7s ease-in-out infinite alternate;
  }
  .btn-journey:hover .emoji {
    animation: lift-off 0.5s ease-in-out infinite alternate;
  }
  .btn-posture:not(:disabled):hover .emoji {
    animation: shrimp-wiggle 0.5s ease-in-out infinite alternate;
  }

  /* ---- KEYFRAMES ---- */
  @keyframes clench {
    0%   { transform: scale(1)    rotate(-3deg); }
    100% { transform: scale(1.28) rotate(5deg); filter: drop-shadow(0 0 6px oklch(0.7 0.12 70.42)); }
  }
  @keyframes stretch-btn {
    0%   { transform: scale(1, 1); }
    30%  { transform: scale(1.18, 0.86); }
    55%  { transform: scale(0.92, 1.12); }
    75%  { transform: scale(1.06, 0.96); }
    90%  { transform: scale(0.98, 1.03); }
    100% { transform: scale(1.04, 1.04); }
  }
  @keyframes unstretched {
    to { transform: scale(1); }
  }
  @keyframes spring-bounce {
    0%   { transform: scaleY(1); }
    25%  { transform: scaleY(0.6) scaleX(1.3); }
    60%  { transform: scaleY(1.4) scaleX(0.85); }
    80%  { transform: scaleY(0.9) scaleX(1.05); }
    100% { transform: scaleY(1) scaleX(1); }
  }
  @keyframes gentle-bob {
    0%,100% { transform: translateY(0) rotate(0deg); }
    25%      { transform: translateY(-3px) rotate(-1deg); }
    75%      { transform: translateY(3px) rotate(1deg); }
  }
  @keyframes seesaw {
    0%   { transform: rotate(-18deg) translateY(2px); }
    100% { transform: rotate(18deg) translateY(-2px); }
  }
  @keyframes lift-off {
    0%   { transform: translate(0, 0) rotate(0deg); }
    100% { transform: translate(2px, -4px) rotate(-8deg); }
  }
  @keyframes shrimp-wiggle {
    0%   { transform: rotate(-15deg) scale(1) translateX(-1px); }
    100% { transform: rotate(15deg)  scale(1.22) translateX(1px); filter: drop-shadow(0 0 5px rgba(244,114,182,0.6)); }
  }
</style>
