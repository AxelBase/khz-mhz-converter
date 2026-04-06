<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | kHz to MHz Converter</title>
	<meta name="description" content="Learn how the kHz to MHz Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:title" content="Privacy Policy | kHz to MHz Converter" />
	<meta property="og:description" content="Learn how the kHz to MHz Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 6, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>kHz to MHz Converter</strong>, a simple client-side web utility. This Privacy Policy explains our approach to user privacy. We are committed to a <strong>privacy-first principle</strong>. The entire tool runs directly in your browser, which means <strong>we do not collect, store, or transmit any personal data</strong>. This policy is provided for transparency so you can understand exactly how your information is handled.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>Because the converter operates entirely client-side, we do not collect any of the following:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong>: Names, email addresses, or any other identifying details.</li>
			<li><strong>Usage Data</strong>: IP addresses, browser type, device information, or location data.</li>
			<li><strong>Input Data</strong>: Any frequency values you enter in kHz or MHz fields are processed locally and never leave your device.</li>
			<li><strong>Analytics or Tracking Data</strong>: We do not use cookies, Google Analytics, pixels, or any tracking technologies.</li>
		</ul>
		<p>All calculations happen in your browser using JavaScript. Your entered values remain on your device only and are cleared when you close or refresh the page.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you use the kHz to MHz Converter:</p>
		<ul>
			<li>You type values into the input fields.</li>
			<li>The conversion between kilohertz and megahertz is performed instantly using simple local JavaScript math.</li>
			<li>No data is sent to any server, third party, or external service.</li>
			<li>The tool is completely <strong>stateless</strong> — nothing is saved between sessions.</li>
		</ul>
		<p>This design ensures <strong>maximum privacy and security</strong>, making the converter suitable even for sensitive engineering or professional work.</p>

		<h2>4. Third-Party Services</h2>
		<p>The site uses Bootstrap via CDN for styling only. These CDNs do not track individual users on our pages. No advertising networks, analytics providers, or data-collecting services are integrated. All core functionality remains fully client-side.</p>

		<h2>5. Cookies and Tracking</h2>
		<p>The kHz to MHz Converter <strong>does not use cookies</strong> or any form of tracking technology. Your session is stateless, and no persistent data is stored on our side.</p>

		<h2>6. Data Security</h2>
		<p>Since we do not collect or store any user data, there is no risk of data breaches from our side. We still recommend following general best practices:</p>
		<ul>
			<li>Use up-to-date browsers and operating systems.</li>
			<li>Be cautious when sharing screenshots or exported results containing sensitive frequencies.</li>
		</ul>

		<h2>7. Children's Privacy</h2>
		<p>This tool is intended for engineers, students, and hobbyists. It is not directed at children under the age of 13. We do not knowingly collect any information from children.</p>

		<h2>8. International Users</h2>
		<p>Because no personal data is collected, the tool complies by design with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA</strong>, and similar laws worldwide.</p>

		<h2>9. Changes to This Policy</h2>
		<p>We may occasionally update this Privacy Policy. Any changes will be posted on this page with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>10. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, feel free to reach out via the GitHub repository linked in the footer.</p>

		<p class="italic-note">By using the kHz to MHz Converter, you agree to this Privacy Policy. Your privacy and data security remain our top priority.</p>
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