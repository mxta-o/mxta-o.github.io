<script lang="ts">
  import { onMount } from 'svelte';
  import BranchCards from './BranchCards.svelte';
  import type { UIAnchor } from './types';

  export let active = false;
  export let progress = 0;
  export let anchor: UIAnchor;
  export let materialized = false;

  // Three cards can't fit one phone screen, so mobile shows them in two pages.
  // 0.33 splits the parent's [0.1, 0.563] content window into equal halves.
  const PAGE_SPLIT = 0.33;

  let isMobile = false;

  onMount(() => {
    const query = window.matchMedia('(max-width: 900px)');
    const sync = () => (isMobile = query.matches);
    sync();
    query.addEventListener('change', sync);
    return () => query.removeEventListener('change', sync);
  });

  $: pageOneActive = active && (!isMobile || progress < PAGE_SPLIT);
  $: pageTwoActive = active && (!isMobile || progress >= PAGE_SPLIT);

  // Position controls: tweak these constants to move the header and body cards.
  
  const EXPERIENCE_HEADER_STYLE = 'right: clamp(5rem, 12vw, 8rem); top: clamp(6rem, 10vh, 8rem);';
  const EXPERIENCE_LEFT_STYLE = 'left: clamp(1rem, 2.8vw, 2rem); top: clamp(3.5rem, 9vh, 10rem);';
  const EXPERIENCE_RIGHT_STYLE = 'left: clamp(8rem, 2.8vw, 2rem); bottom: clamp(1.5rem, 5vh, 4rem);';
  const EXPERIENCE_THIRD_STYLE = 'right: clamp(1rem, 4vw, 2.4rem); top: clamp(30vh, 24vh, 28vh);';
</script>

<BranchCards
  active={pageOneActive}
  {progress}
  {anchor}
  {materialized}
  showAnchor={!isMobile}
  headerTitle="Work"
  headerStyle={EXPERIENCE_HEADER_STYLE}
  headerWidth="clamp(14rem, 12vw, 12rem)"
  headerFloatAmplitude={4}
  leftTitle="Fullstack Engineer @ Circe"
  leftLines={[
    'Internship · Dec 2025 to Jul 2026',
    '• Developed and shipped production-ready frontend features using React and TypeScript, enhancing usability and performance.',
    '• Collaborated with engineers and product stakeholders to transform product concepts into polished user experiences.',
    '• Resolved user authentication issues related to AWS Cognito, ensuring a seamless user experience.',
    '• Integrated RESTful services with Python (FastAPI) and PostgreSQL to support user profile workflows.'
  ]}
  thirdTitle="Founding Software Engineer @ ForegoneAI"
  thirdLines={[
    'Pre-seed AI startup · Sep 2026 to Now',
    '• Building from 0 → 1 as one of the first engineers across the entire stack',
    '• Owned the design and built the platform revolving around the LLM, HANA in Next.js and TypeScript',
    '• Shipped backend features with FastAPI and Supabase PostgreSQL, including auth and organization-level data isolation.',
  ]}
  thirdStyle={EXPERIENCE_THIRD_STYLE}
  thirdWidth="clamp(18rem, 28vw, 26rem)"
  leftStyle={EXPERIENCE_LEFT_STYLE}
  leftWidth="clamp(22rem, 34vw, 36rem)"
/>

<BranchCards
  active={pageTwoActive}
  {progress}
  {anchor}
  {materialized}
  showAnchor={false}
  rightTitle="Trajectory"
  rightLines={[
    'Current focus:',
    '• learning C++',
    '• challenging projects (graphics rendering or a chess engine)',
    '• exploring other domains of programming'
  ]}
  rightStyle={EXPERIENCE_RIGHT_STYLE}
  rightWidth="clamp(22rem, 34vw, 36rem)"
/>
