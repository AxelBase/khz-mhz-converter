<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | kHz to MHz Converter</title>
	<meta name="description" content="Read the terms and conditions for using the kHz to MHz Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | kHz to MHz Converter" />
	<meta property="og:description" content="Read the terms and conditions for using the kHz to MHz Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 6, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>kHz to MHz Converter</strong>. These Terms and Conditions govern your use of this free, client-side web utility. By accessing or using the tool, you agree to be bound by these terms. If you do not agree, please discontinue use immediately.</p>

		<h2>2. Description of Service</h2>
		<p>The kHz to MHz Converter is a simple, stateless, browser-based tool that provides <strong>real-time bidirectional conversion</strong> between kilohertz (kHz) and megahertz (MHz) with five decimal places of precision. All processing occurs locally in your browser. No data is sent to any server.</p>

		<h2>3. Acceptable Use</h2>
		<p>You may use the converter for personal, educational, and professional purposes. You agree not to:</p>
		<ul>
			<li>Use the tool for any illegal or unauthorized purpose.</li>
			<li>Attempt to reverse engineer, modify, or distribute the underlying code without permission.</li>
			<li>Overload or disrupt the service in any way (though this is unlikely as it is fully static and client-side).</li>
		</ul>

		<h2>4. Accuracy and Limitations</h2>
		<p>While we strive for high accuracy using standard JavaScript math operations, the tool is provided <strong>as is</strong>. Frequency conversions are based on exact mathematical relationships (1 MHz = 1000 kHz). Results should be verified for critical applications. We are not responsible for any errors, losses, or damages arising from the use of this tool.</p>

		<h2>5. Intellectual Property</h2>
		<p>The design, layout, and code of the kHz to MHz Converter are protected by copyright. You may not copy, redistribute, or create derivative works without explicit permission, except for personal non-commercial use.</p>

		<h2>6. Disclaimer of Warranties</h2>
		<p>The tool is offered <strong>without any warranties</strong>, express or implied. We do not guarantee uninterrupted access, perfect accuracy, or suitability for any particular purpose. Use of the converter is at your own risk.</p>

		<h2>7. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the tool.</p>

		<h2>8. Modifications to the Service</h2>
		<p>We reserve the right to modify, update, or discontinue the converter at any time without notice. Continued use after changes constitutes acceptance of the new terms.</p>

		<h2>9. Governing Law</h2>
		<p>These terms are governed by the laws of the jurisdiction where the user resides, to the extent applicable for a static web tool.</p>

		<h2>10. Contact</h2>
		<p>If you have any questions about these Terms and Conditions, please refer to the GitHub repository linked in the site footer.</p>

		<p class="italic-note">Thank you for using the <strong>kHz to MHz Converter</strong>. We hope it serves as a fast and accurate tool for all your frequency conversion needs.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		padding-top: 2rem;
		padding-bottom: 4rem;
	}

	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
		font-size: 0.9rem;
		color: var(--text-secondary);
	}
	.breadcrumbs a {
		color: var(--accent-secondary);
	}
	.breadcrumbs a:hover {
		text-decoration: underline;
	}
	.breadcrumbs p {
		margin: 0;
	}

	.prose {
		line-height: 1.8;
	}

	.prose .post-meta {
		color: var(--text-secondary);
		font-size: 0.9rem;
		margin-bottom: 2rem;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 1rem;
	}

	.prose h1, .prose h2 {
		color: var(--accent-secondary);
	}

	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}

	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid var(--secondary-bg);
		padding-bottom: 0.5rem;
	}

	.prose p {
		color: var(--text-primary);
	}

	.prose ul {
		list-style-type: '→ ';
		padding-left: 1.5rem;
		color: var(--text-primary);
	}
	.prose ul li::marker {
		color: var(--accent-primary);
	}
	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>