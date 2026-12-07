<script>
    import { onMount } from 'svelte';

    /** @type {{stream: MediaStream}} */
    let { stream } = $props();

    let bars = $state(Array(40).fill(4));
    let level = $state(0);
    let needsResume = $state(false);
    let error = $state('');

    /** @type {AudioContext | undefined} */
    let audioContext;

    async function resumeAudio() {
        try {
            await audioContext?.resume();
            needsResume = audioContext?.state !== 'running';
        } catch {
            needsResume = true;
        }
    }

    onMount(() => {
        try {
            const context = new AudioContext();
            audioContext = context;

            const analyser = context.createAnalyser();
            analyser.fftSize = 256;

            const source = context.createMediaStreamSource(stream);
            source.connect(analyser);

            const data = new Uint8Array(analyser.frequencyBinCount);

            let animationFrame = 0;

            function animate() {
                analyser.getByteFrequencyData(data);

                bars = Array.from({ length: 40 }, (_, i) =>
                    Math.max(4, data[i] / 255 * 100)
                );

                level = Math.round(
                    data.reduce((sum, value) => sum + value, 0)
                    / data.length / 255 * 100
                );

                needsResume = context.state !== 'running';

                animationFrame = requestAnimationFrame(animate);
            }

            void resumeAudio();
            animate();

            return () => {
                cancelAnimationFrame(animationFrame);
                source.disconnect();
                analyser.disconnect();

                void context.close().catch(() => {});

                audioContext = undefined;
            };

        } catch {
            error = 'Audio visualization is unavailable.';
            void audioContext?.close().catch(() => {});
        }
    });
</script>

<div class="w-full px-4 sm:px-6">

    {#if error}

        <p role="alert" class="text-center text-red-400 text-sm">
            {error}
        </p>

    {:else}

        <!-- Audiobalken -->
        <div
            class="flex items-center justify-center gap-1 h-16 sm:h-28 lg:h-36"
            aria-hidden="true"
        >

            {#each bars as height}

                <div
                    class="flex-1 max-w-2 rounded-full bg-gradient-to-t from-violet-700 to-violet-300"
                    style:height={`${height}%`}
                ></div>

            {/each}

        </div>

        <!-- Signalpegel -->
        <div class="mt-3 max-w-xs mx-auto">

            <div class="flex justify-between text-xs text-zinc-400 mb-2">
                <span>Signal level</span>
                <span>{level}%</span>
            </div>

            <div class="h-1.5 bg-zinc-800 rounded-full overflow-hidden">

                <div
                    class="h-full rounded-full bg-violet-500"
                    style:width={`${level}%`}
                ></div>

            </div>

        </div>

        {#if needsResume}

            <button
                onclick={resumeAudio}
                class="block mx-auto mt-3 text-sm text-violet-400 underline"
            >
                Enable visualizer
            </button>

        {:else}

            <p class="text-center text-violet-400 text-sm mt-3">
                Microphone is active
            </p>

        {/if}

        <p class="text-center text-zinc-500 text-xs mt-2">
            Real-time audio visualization
        </p>

    {/if}

</div>