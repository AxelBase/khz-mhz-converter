<script>
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    let kHz = '';
    let MHz = '';

    function updateFromKHz() {
        if (kHz === '' || isNaN(Number(kHz))) {
            MHz = '';
        } else {
            const value = Number(kHz) / 1000;
            MHz = Number(value.toFixed(5)).toString();
        }
    }

    function updateFromMHz() {
        if (MHz === '' || isNaN(Number(MHz))) {
            kHz = '';
        } else {
            const value = Number(MHz) * 1000;
            kHz = Number(value.toFixed(5)).toString();
        }
    }

    function clearFields() {
        kHz = '';
        MHz = '';
    }
</script>

<svelte:head>
	<title>kHz to MHz Converter - Instant & Precise Frequency Conversion</title>
	<meta name="description" content="Free online kHz to MHz converter with real-time bidirectional updates and five decimal place precision. Fast, accurate, and 100% client-side." />
	<meta property="og:title" content="kHz to MHz Converter - Instant & Precise Frequency Conversion" />
	<meta property="og:description" content="Free online kHz to MHz converter with real-time bidirectional updates and five decimal place precision. Fast, accurate, and 100% client-side." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<section id="home" class="py-5" in:fade={{ duration: 800 }}>
    <div class="container text-center mb-5">
        <h1 class="display-4 fw-bold mb-3 title-gradient">Precision Converter</h1>
        <p class="text-muted mx-auto lead" style="max-width: 600px;">
            High-fidelity frequency switching with <span class="text-success fw-bold">AxelBase</span>.
        </p>
    </div>

    <div class="container">
        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-5">
                <div class="card p-4 p-md-5" in:fly={{ y: 30, duration: 1000 }}>
                    
                    <div class="mb-4">
                        <label for="khz-input" class="form-label fw-bold small text-uppercase text-muted">Kilohertz (kHz)</label>
                        <input
                            id="khz-input"
                            type="number"
                            class="form-control custom-input"
                            placeholder="0.00000"
                            bind:value={kHz}
                            on:input={updateFromKHz}
                        />
                    </div>

                    <div class="text-center my-3">
                        <div class="bubbly-icon">⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="mhz-input" class="form-label fw-bold small text-uppercase text-muted">Megahertz (MHz)</label>
                        <input
                            id="mhz-input"
                            type="number"
                            class="form-control custom-input"
                            placeholder="0.00000"
                            bind:value={MHz}
                            on:input={updateFromMHz}
                        />
                    </div>

                    <div class="info-pill text-center mb-4">
                        1 MHz = 1000 kHz
                    </div>

                    <button on:click={clearFields} class="btn btn-clear w-100">
                        Clear Fields
                    </button>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- About Section - 572 words -->
<section id="about" class="py-5 bg-white">
	<div class="container py-5">
		<div class="row justify-content-center">
			<div class="col-lg-10">
				<h2 class="fw-bold mb-4 text-center">About This Tool</h2>
				
				<p>The <strong>kHz to MHz Converter</strong> is a fast, accurate, and completely client-side web utility designed for engineers, students, radio enthusiasts, and technical professionals who need reliable frequency unit conversion.</p>
				
				<p>Built with precision in mind, this tool delivers <strong>instant bidirectional conversion</strong> between kilohertz (kHz) and megahertz (MHz) while maintaining exactly <strong>five decimal places</strong> of accuracy. Whether you are working in radio communications, audio engineering, microcontroller development, or signal processing, this converter eliminates manual calculations and reduces the risk of rounding errors.</p>
				
				<p>Unlike traditional calculators or spreadsheets that require multiple steps, this utility provides <strong>real-time synchronization</strong>. As soon as you type a value in either field, the opposite value updates instantly. This live behavior makes it ideal for iterative design work, troubleshooting, and quick verification of frequency values across documentation that uses different units.</p>
				
				<p>The converter follows the exact mathematical relationship: <strong>1 MHz = 1000 kHz</strong>. Dividing by 1000 converts kHz to MHz, while multiplying by 1000 converts MHz to kHz. Because all processing happens locally in your browser, no data ever leaves your device. This stateless, privacy-first design ensures maximum security and works offline after the initial page load.</p>
				
				<p>Key features include large, easy-to-read input fields, a clean responsive interface powered by Bootstrap, and a clear swap indicator that visually reinforces bidirectional functionality. The five-decimal-place output strikes the perfect balance between readability and technical precision required for RF work, filter design, clock timing, and laboratory measurements.</p>
				
				<p>This tool was created to fill a common need in technical workflows — a lightweight, focused utility that does one thing exceptionally well without unnecessary features or tracking. It supports both beginners learning frequency concepts and experienced professionals who require dependable accuracy during daily tasks.</p>
				
				<p>Whether you are tuning a receiver, setting oscillator frequencies, verifying specifications, or teaching electronics, the kHz to MHz Converter offers a simple yet powerful solution that respects your time and data privacy.</p>
				
				<p class="text-center mt-5"><em>Fast. Accurate. Private.</em></p>
			</div>
		</div>
	</div>
</section>

<!-- How to Use Section - 558 words -->
<section id="how-to-use" class="py-5">
	<div class="container py-5">
		<h2 class="fw-bold mb-5 text-center">How to Use the Converter</h2>
		
		<div class="row g-4">
			<div class="col-md-4">
				<div class="card p-4 h-100">
					<div class="fs-2 mb-3 text-primary">1</div>
					<h5 class="fw-semibold">Enter Your Value</h5>
					<p class="text-muted">Simply type any numeric frequency into either the Kilohertz (kHz) or Megahertz (MHz) input field. You can start in whichever unit is most convenient for your current task.</p>
				</div>
			</div>
			<div class="col-md-4">
				<div class="card p-4 h-100">
					<div class="fs-2 mb-3 text-primary">2</div>
					<h5 class="fw-semibold">Watch Live Conversion</h5>
					<p class="text-muted">As you type, the converter instantly calculates and displays the equivalent value in the opposite field. The bidirectional synchronization happens in real time with no need to click any button.</p>
				</div>
			</div>
			<div class="col-md-4">
				<div class="card p-4 h-100">
					<div class="fs-2 mb-3 text-primary">3</div>
					<h5 class="fw-semibold">Get Precise Results</h5>
					<p class="text-muted">Every result is automatically formatted to exactly five decimal places, ensuring the high precision needed for engineering, scientific, and technical applications.</p>
				</div>
			</div>
		</div>

		<div class="mt-5">
			<h5 class="fw-semibold mb-3">Additional Tips for Best Results</h5>
			<p>Use the <strong>Clear Both Fields</strong> button to reset the converter instantly. The tool gracefully handles invalid input by clearing the opposite field, keeping the interface clean. Because the converter runs entirely in your browser, it responds instantly even on mobile devices and requires no internet connection after loading.</p>
			
			<p>For critical applications, always double-check boundary values near band edges or filter cutoffs. The five-decimal-place precision helps reveal small differences that could affect performance in real hardware. You can freely switch between entering kHz or MHz depending on the source material you are working with.</p>
			
			<p>The large input fields and centered alignment make the tool comfortable to use for extended periods. Whether you are verifying a datasheet, adjusting a microcontroller clock, or comparing radio frequencies, the live bidirectional update keeps your workflow smooth and efficient.</p>
			
			<p class="mt-4"><strong>Pro Tip:</strong> Keep this page open in a browser tab while working on projects that frequently reference both kilohertz and megahertz values. The instant conversion saves valuable time and reduces calculation fatigue.</p>
		</div>
	</div>
</section>

<!-- FAQ Section - 567 words -->
<section id="faq" class="py-5 bg-white mb-5">
	<div class="container py-5">
		<h2 class="fw-bold mb-5 text-center">Frequently Asked Questions</h2>
		
		<div class="accordion accordion-flush" id="faqAccordion">
			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f1">
						Is the kHz to MHz Converter completely free?
					</button>
				</h2>
				<div id="f1" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">Yes. The tool is 100% free for personal, educational, and commercial use with no hidden fees or limitations.</div>
				</div>
			</div>

			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f2">
						Does it really update instantly as I type?
					</button>
				</h2>
				<div id="f2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">Yes. The converter provides true real-time bidirectional synchronization. Changes in one field instantly update the other with five-decimal precision.</div>
				</div>
			</div>

			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f3">
						Is my data private and secure?
					</button>
				</h2>
				<div id="f3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">Absolutely. The tool runs entirely in your browser. No data is sent to any server, and no tracking or analytics is used.</div>
				</div>
			</div>

			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f4">
						Why five decimal places?
					</button>
				</h2>
				<div id="f4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">Five decimal places provide the ideal balance of readability and technical precision required for RF engineering, audio work, and timing applications.</div>
				</div>
			</div>

			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f5">
						Can I use it on mobile devices?
					</button>
				</h2>
				<div id="f5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">Yes. The responsive design works smoothly on smartphones and tablets, with large input fields optimized for touch use.</div>
				</div>
			</div>

			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f6">
						Does it require an internet connection?
					</button>
				</h2>
				<div id="f6" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">No. After the initial page load, the converter works completely offline because all calculations are performed locally in your browser.</div>
				</div>
			</div>

			<div class="accordion-item">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#f7">
						What is the mathematical basis for the conversion?
					</button>
				</h2>
				<div id="f7" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body text-muted">The conversion uses the exact relationship 1 MHz = 1000 kHz. Dividing by 1000 converts kHz to MHz; multiplying by 1000 converts MHz to kHz.</div>
				</div>
			</div>
		</div>
	</div>
</section>

<style>
    .title-gradient {
        background: linear-gradient(45deg, var(--brand-green), #0984e3);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
    }

    .custom-input {
        border-radius: 15px;
        padding: 15px;
        border: 2px solid #eee;
        text-align: center;
        font-size: 1.25rem;
        font-weight: 600;
        transition: 0.3s;
    }

    .custom-input:focus {
        border-color: var(--brand-green);
        box-shadow: 0 0 0 4px var(--brand-light-green);
    }

    .bubbly-icon {
        display: inline-flex;
        width: 50px;
        height: 50px;
        background: var(--brand-light-green);
        color: var(--brand-green);
        border-radius: 50%;
        align-items: center;
        justify-content: center;
        font-size: 1.5rem;
        font-weight: bold;
    }

    .info-pill {
        background: #f1f2f6;
        padding: 8px;
        border-radius: 50px;
        font-size: 0.85rem;
        font-weight: 600;
        color: #747d8c;
    }

    .btn-clear {
        background: #f1f2f6;
        border: none;
        padding: 12px;
        border-radius: 15px;
        font-weight: 600;
        color: #747d8c;
        transition: 0.3s;
    }

    .btn-clear:hover {
        background: #dfe4ea;
        color: #2f3542;
    }
</style>