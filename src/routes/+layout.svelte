<script>
	import Icon from '@iconify/svelte';
	import favicon from '$lib/assets/favicon.png';
	import '@fontsource-variable/inter';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children?.()}

<nav>
	<div class="nav-container">
		<a href="/" class="logo">
			<img src="/img/logo.png" alt="Incorvia logo" />
		</a>
		<ul class="nav-links">
			<li>
				<a href="/product">Product<Icon icon="icon-park-outline:down" width="16" height="16" /></a>
			</li>
			<li>
				<a href="/solutions"
					>Solutions<Icon icon="icon-park-outline:down" width="16" height="16" /></a
				>
			</li>
			<li>
				<a href="/resources"
					>Resources<Icon icon="icon-park-outline:down" width="16" height="16" /></a
				>
			</li>
			<li><a href="/pricing">Pricing</a></li>
			<li><a href="/enterprise">Enterprise</a></li>
		</ul>
		<div class="nav-actions">
			<a href="/login" class="login-link">Login</a>
			<a href="/start-trial" class="trial-btn">Start Trial</a>
			<a href="/get-a-demo" class="demo-btn">Get a demo</a>
		</div>
	</div>
</nav>

<footer>
	<div class="footer-container">
		<div class="footer-logo">
			<img src="/img/logo-footer.png" alt="Incorvia logo" />
		</div>
		<div class="footer-content">
			<div class="footer-left">
				<div class="footer-section">
					<div class="footer-header">About Us</div>
					<ul>
						<li><a href="/our-company">Our Company</a></li>
						<li><a href="/brand-equity">Brand Equity</a></li>
						<li><a href="/contact-us">Contact Us</a></li>
						<li><a href="/recruitment">Recruitment</a></li>
						<li><a href="/recent-events">Recent Events</a></li>
						<li><a href="/podcast">Podcast</a></li>
						<li><a href="/blog">Blog</a></li>
						<li><a href="/client">Client</a></li>
					</ul>
				</div>
				<div class="footer-section">
					<div class="footer-header">Resources</div>
					<ul>
						<li><a href="/working-remotely">Working Remotely</a></li>
						<li><a href="/security">Security</a></li>
						<li><a href="/customer-stories">Customer Stories</a></li>
						<li><a href="/faqs">FAQs</a></li>
						<li><a href="/partners">Partners</a></li>
						<li><a href="/marketplace">Marketplace</a></li>
						<li><a href="/integrations">Integrations</a></li>
						<li><a href="/training-and-certifications">Training and Certifications</a></li>
						<li><a href="/refer-incorvia">Refer Incorvia</a></li>
					</ul>
				</div>
				<div class="footer-section">
					<div class="footer-header">Community</div>
					<ul>
						<li><a href="/tutorial-videos">Tutorial Videos</a></li>
						<li><a href="/document">Document</a></li>
						<li><a href="/forum">Forum</a></li>
					</ul>
				</div>
			</div>
			<div class="footer-right">
				<p>
					Incorvia is one of the fastest-growing software service providers in the world, dedicated
					to providing efficient and intelligent open-source solutions for enterprise management.
					Over 7.5 million users have chosen Incorvia for their digital transformation. Through a
					suite of highly integrated, easy-to-use business applications that cover the entire
					business chain, Incorvia helps businesses achieve information technology transformation,
					reduce costs, increase efficiency, and unleash their growth potential.
				</p>
				<!-- <p>
					Incorvia is an all-in-one project management platform that helps teams plan, track, and
					deliver projects 3x faster. From task management and time tracking to resource planning
					and client collaboration, everything your team needs is in one place.
				</p> -->
				<p>
					Incorvia's unique value lies in being an extremely easy to use yet fully integrated
					application.
				</p>
				<div class="social-icons">
					<!-- Add your social media icons here -->
					<a href="#" aria-label="Facebook"
						><Icon icon="ri:facebook-fill" width="24" height="24" /></a
					>
					<a href="#" aria-label="Twitter"><Icon icon="prime:twitter" width="20" height="20" /></a>
					<a href="#" aria-label="LinkedIn"><Icon icon="mdi:linkedin" width="24" height="24" /></a>
					<a href="#" aria-label="Instagram"><Icon icon="mdi:instagram" width="24" height="24" /></a
					>
					<a href="#" aria-label="Tiktok"
						><Icon icon="ic:baseline-tiktok" width="24" height="24" /></a
					>
					<a href="#" aria-label="Phone"><Icon icon="basil:phone-solid" width="24" height="24" /></a
					><a href="#" aria-label="Whatsapp"
						><Icon icon="ic:baseline-whatsapp" width="24" height="24" /></a
					>
				</div>
			</div>
		</div>
		<div class="footer-bottom">
			<p>&copy; {new Date().getFullYear()} Incorvia. All rights reserved.</p>
			<div class="footer-links">
				<a href="/terms-of-service">Terms of Service</a>
				<a href="/privacy-policy">Privacy Policy</a>
				<a href="/cookie-policy">Cookie Policy</a>
			</div>
		</div>
	</div>
</footer>

<style lang="scss">
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: 'Inter Variable', sans-serif;
	}

	nav {
		background: rgba(255, 255, 255, 0.95);
		backdrop-filter: blur(10px);
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 1000;
		padding: 1rem 2rem;
		box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
	}

	.nav-container {
		display: flex;
		align-items: center;
		justify-content: space-between;
		max-width: 1200px;
		margin: 0 auto;
		gap: 2rem;
	}

	.logo img {
		height: 32px;
	}

	// .nav-links {
	// 	display: flex;
	// 	justify-content: center;
	// 	flex: 1;
	// 	list-style: none;
	// }

	.nav-links {
		display: flex;
		justify-content: flex-start;
		flex: 1;
		list-style: none;
		margin: 0;
		padding: 0;
	}

	.nav-links a {
		color: #333;
		font-size: 0.9rem;
		padding: 0.5rem 1rem;
		border-radius: 4px;
		text-decoration: none;
		transition: color 0.3s ease;
		display: flex;
		align-items: center;
		gap: 0.25rem;
	}

	.nav-links a:hover,
	.login-link:hover {
		background-color: rgba(0, 0, 0, 0.05);
		transition: background-color 0.3s ease;
	}

	.nav-actions {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.login-link {
		color: #333;
		font-size: 0.9rem;
		text-decoration: none;
		padding: 0.5rem 1rem;
		border-radius: 4px;
		transition: color 0.3s ease;
	}

	.trial-btn,
	.demo-btn {
		color: black;
		background: transparent;
		padding: 0.5rem 1.1rem;
		border: 2px solid black;
		border-radius: 8px;
		font-size: 0.9rem;
		text-decoration: none;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			background-color 0.3s ease,
			color 0.3s ease;
	}

	.trial-btn:hover,
	.demo-btn:hover {
		color: white;
		background: black;
	}

	footer {
		background: black;
		color: white;
		margin-top: auto;
		padding: 3rem 2rem 1rem;
	}

	.footer-container {
		max-width: 1200px;
		margin: 0 auto;
	}

	.footer-logo {
		text-align: center;
		margin-bottom: 2rem;
	}

	.footer-logo img {
		height: 30px;
		width: auto;
	}

	.footer-content {
		display: flex;
		gap: 3rem;
		margin-bottom: 2rem;
	}

	.footer-left {
		flex: 1;
		display: flex;
		gap: 4rem;
	}

	.footer-right {
		flex: 1;
	}

	.footer-right p {
		margin: 0 0 1rem 0;
		opacity: 0.8;
		line-height: 1.6;
	}

	.footer-right p:last-of-type {
		margin-bottom: 1.5rem;
	}

	.social-icons {
		display: flex;
		gap: 1rem;
	}

	.social-icons a {
		font-size: 1.5rem;
		text-decoration: none;
		transition: transform 0.3s ease;
		color: rgba(255, 255, 255, 0.8);
	}

	.social-icons a:hover {
		transform: translateY(-2px);
		color: white;
	}

	.footer-header {
		margin: 0 0 1rem 0;
		font-size: 1.25rem;
		font-weight: 500;
		color: white;
	}

	.footer-section p {
		margin: 0;
		opacity: 0.8;
		line-height: 1.6;
	}

	.footer-section ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.footer-section ul li {
		margin-bottom: 0.5rem;
	}

	.footer-section a {
		color: rgba(255, 255, 255, 0.8);
		text-decoration: none;
		transition: color 0.3s ease;
	}

	.footer-section a:hover {
		color: white;
	}

	.footer-bottom {
		border-top: 1px solid rgba(255, 255, 255, 0.2);
		padding-top: 1rem;
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 0.9rem;
		flex-wrap: wrap;
		opacity: 0.7;
	}

	.footer-links {
		display: flex;
		gap: 1.5rem;
	}

	.footer-links a {
		color: rgba(255, 255, 255, 0.8);
		text-decoration: none;
		transition: color 0.3s ease;
	}

	.footer-links a:hover {
		color: white;
	}

	@media (max-width: 1024px) and (min-width: 769px) {
		.footer-content {
			flex-direction: column;
			gap: 2rem;
		}

		.footer-left {
			display: grid;
			grid-template-columns: repeat(3, 1fr);
			gap: 2rem;
			flex: none;
		}

		.footer-right {
			margin-top: 1rem;
		}

		.footer-container {
			max-width: 700px;
			margin: 0 auto;
		}
	}

	@media (max-width: 768px) {
		nav {
			padding: 1rem;
		}

		.nav-links {
			display: none;
		}

		.footer-content {
			flex-direction: column;
			gap: 2rem;
		}

		.footer-left {
			display: grid;
			grid-template-columns: repeat(2, 1fr);
			gap: 1.5rem;
			flex: none;
		}

		footer {
			padding: 2rem 1rem 1rem;
		}
	}
</style>
