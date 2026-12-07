<script>
    import { onMount } from 'svelte';

    /** @type {{stream: MediaStream}} */
    let { stream } = $props();

    let waveform = $state('0,90 800,90');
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
            analyser.fftSize = 1024;

            const source = context.createMediaStreamSource(stream);
            source.connect(analyser);

            const data = new Uint8Array(analyser.fftSize);

            let animationFrame = 0;

            function animate() {
                // Aktuelle Audiosignale lesen
                analyser.getByteTimeDomainData(data);

                // Wellenform erzeugen
                waveform = Array.from(data, (value, i) => {
                    const x = i / (data.length - 1) * 800;
                    const y = 90 + (value - 128) / 128 * 85;

                    return `${x},${y}`;
                }).join(' ');

                // Signalstärke berechnen
                const rms = Math.sqrt(
                    data.reduce((sum, value) => {
                        return sum + ((value - 128) / 128) ** 2;
                    }, 0) / data.length
                );

                level = Math.min(100, Math.round(rms * 300));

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

<div class="visualizer">

    <div class="visualizer-header">
        <div class="signal-status">
            <span class="indicator"></span>
            LIVE INPUT
        </div>

        <span>WAVEFORM</span>
    </div>

    {#if error}

        <p class="error" role="alert">{error}</p>

    {:else}

        <div class="waveform-container">

            <div class="axis">
                <span>+1.0</span>
                <span>+0.5</span>
                <span>0.0</span>
                <span>-0.5</span>
                <span>-1.0</span>
            </div>

            <svg
                viewBox="0 0 800 180"
                preserveAspectRatio="none"
                aria-hidden="true"
            >
                <!-- Vertikale Rasterlinien -->
                {#each Array(21) as _, i}
                    <line
                        x1={i * 40}
                        y1="0"
                        x2={i * 40}
                        y2="180"
                        stroke="#292e2d"
                        stroke-width="1"
                    />
                {/each}

                <!-- Horizontale Rasterlinien -->
                {#each Array(9) as _, i}
                    <line
                        x1="0"
                        y1={i * 22.5}
                        x2="800"
                        y2={i * 22.5}
                        stroke="#292e2d"
                        stroke-width="1"
                    />
                {/each}

                <!-- Mittellinie -->
                <line
                    x1="0"
                    y1="90"
                    x2="800"
                    y2="90"
                    stroke="#46504c"
                />

                <!-- Echte Live-Wellenform -->
                <polyline
                    points={waveform}
                    fill="none"
                    stroke="#5ed5bd"
                    stroke-width="1.5"
                    vector-effect="non-scaling-stroke"
                />

            </svg>

        </div>

        <div class="meter-section">

            <div class="meter-header">
                <span>INPUT LEVEL</span>
                <span>{level}%</span>
            </div>

            <div class="meter">

                {#each Array(40) as _, i}

                    <div
                        class="segment"
                        class:active={level > i * 2.5}
                        class:warning={i >= 28 && i < 36}
                        class:danger={i >= 36}
                    ></div>

                {/each}

            </div>

            <div class="meter-scale">
                <span>0</span>
                <span>25</span>
                <span>50</span>
                <span>75</span>
                <span>100</span>
            </div>

        </div>

        {#if needsResume}

            <button onclick={resumeAudio}>
                Enable audio visualization
            </button>

        {:else}

            <div class="footer">
                <span>● Microphone active</span>
                <span>Real-time signal</span>
            </div>

        {/if}

    {/if}

</div>

<style>
    .visualizer {
        width: 100%;
        padding: 20px;
        color: #a4aaa8;
        font-family: Arial, sans-serif;
    }

    .visualizer-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-size: 10px;
        letter-spacing: 1.5px;
        margin-bottom: 16px;
    }

    .signal-status {
        display: flex;
        align-items: center;
        gap: 8px;
        color: #5ed5bd;
    }

    .indicator {
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: #5ed5bd;
    }

    .waveform-container {
        display: flex;
        height: clamp(120px, 24vw, 280px);
        background: #141716;
        border: 1px solid #363c39;
    }

    .axis {
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        padding: 6px;
        width: 38px;
        flex-shrink: 0;
        font-family: monospace;
        font-size: 9px;
        border-right: 1px solid #363c39;
    }

    svg {
        width: 100%;
        min-width: 0;
        height: 100%;
    }

    .meter-section {
        margin-top: 24px;
    }

    .meter-header,
    .meter-scale {
        display: flex;
        justify-content: space-between;
        font-family: monospace;
        font-size: 10px;
    }

    .meter {
        display: flex;
        gap: 3px;
        height: 15px;
        margin: 10px 0;
    }

    .segment {
        flex: 1;
        background: #2c322f;
    }

    .segment.active {
        background: #5ed5bd;
    }

    .segment.warning.active {
        background: #d6b45c;
    }

    .segment.danger.active {
        background: #e74b4b;
    }

    .meter-scale {
        color: #737b77;
    }

    .footer {
        display: flex;
        justify-content: space-between;
        gap: 10px;
        margin-top: 20px;
        font-size: 10px;
    }

    .footer span:first-child {
        color: #5ed5bd;
    }

    button {
        display: block;
        margin: 15px auto 0;
        padding: 8px 14px;
        border: 1px solid #5ed5bd;
        background: transparent;
        color: #5ed5bd;
        font-size: 12px;
        cursor: pointer;
    }

    button:hover {
        background: #243d36;
    }

    .error {
        color: #e74b4b;
        font-size: 13px;
    }
</style>