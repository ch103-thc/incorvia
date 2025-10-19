<script>
	import Icon from '@iconify/svelte';

	let openFaqIndex = null;

	function toggleFaq(index) {
		openFaqIndex = openFaqIndex === index ? null : index;
	}

	const faqs = [
		{
			question: 'How does the free trial work?',
			answer:
				'Our free trial gives you full access to all features for 30 days. No credit card required to start. You can cancel anytime during the trial period without any charges.',
			icon: 'mdi:clock-outline'
		},
		{
			question: 'Can I upgrade or downgrade my plan anytime?',
			answer:
				'Yes. You can start with the Launch plan and upgrade to Scale or Max as your team grows. Upgrades take effect immediately with prorated billing. Downgrades apply at the next billing cycle.',
			icon: 'mdi:arrow-up-down'
		},
		{
			question: 'What payment methods do you accept?',
			answer:
				'We accept all major credit cards (Visa, MasterCard, American Express), PayPal, and bank transfers for Enterprise customers. All payments are processed securely through our encrypted payment system.',
			icon: 'mdi:credit-card-outline'
		},
		{
			question: 'Is my data secure and backed up?',
			answer:
				'All plans include standard security with encrypted data storage. Scale adds enhanced protection with two-factor authentication, while Max offers enterprise-grade security and compliance with daily backups.',
			icon: 'mdi:shield-lock-outline'
		},
		{
			question: 'Do you offer customer support?',
			answer:
				'Yes! We provide email support for all plans. Launch users receive email support within 48 hours. Scale users enjoy priority support with 12-hour response time, and Max users get 24/7 dedicated support with a personal account manager.',
			icon: 'mdi:message-text-outline'
		},
		{
			question: 'Can I integrate with other tools?',
			answer:
				'We offer integrations with 100+ popular tools including Slack, Google Workspace, Microsoft 365, Salesforce, and more. Launch supports basic integrations, Scale includes multi-device syncing, and Max unlocks full custom API access and advanced integrations with enterprise systems.',
			icon: 'mdi:puzzle-outline'
		},
		{
			question: 'What happens if I cancel my subscription?',
			answer:
				"You can cancel anytime without penalties. Your account will remain active until the end of your current billing period. After cancellation, you'll have 30 days to export your data before it's permanently deleted.",
			icon: 'mdi:cancel'
		},
		{
			question: 'Do you offer discounts for annual plans?',
			answer:
				'Yes! Save 20% when you choose annual billing for any plan. Larger teams and organisations using the Max plan can contact sales for additional enterprise discounts.',
			icon: 'mdi:tag-outline'
		}
	];

	const features = [
		{
			icon: 'mynaui:lightning',
			title: 'Lightning Fast',
			description:
				'Experience blazing fast performance that keeps your team productive and efficient.'
		},
		{
			icon: 'stash:shield-check',
			title: 'Secure & Reliable',
			description: 'Enterprise-grade security with 99.9% uptime guarantee to keep your data safe.'
		},
		{
			icon: 'mdi:puzzle-outline',
			title: 'Easy Integration',
			description: 'Seamlessly connect with your favorite tools and workflows in minutes.'
		},
		{
			icon: 'streamline-ultimate:google-analytics-logo',
			title: 'Advanced Analytics',
			description: 'Get actionable insights with powerful analytics and reporting tools.'
		}
	];

	const integrations = [
		{
			name: 'Slack',
			description: 'Send notifications and updates directly to your team channels.',
			image: '/img/slack.png'
		},
		{
			name: 'Google Analytics',
			description: 'Unlock powerful insights with campaign, website, or landing page data.',
			image: '/img/google-analytics.png'
		},
		{
			name: 'Canva',
			description: 'Create compelling visuals for your marketing.',
			image: '/img/canva.png'
		},
		{
			name: 'Salesforce',
			description: 'Integrate customer data and automate sales workflows.',
			image: '/img/salesforce.png'
		},
		{
			name: 'Zoom',
			description: 'Schedule and join meetings directly from your workspace.',
			image: '/img/zoom.png'
		},
		{
			name: 'Zapier',
			description: 'Automatically pass data between web services without a single line of code.',
			image: '/img/zapier.png'
		},
		{
			name: 'Squarespace',
			description: 'Connect your website content, forms, and analytics seamlessly.',
			image: '/img/squarespace.png'
		},
		{
			name: 'Dropbox',
			description: 'Access and share files from your cloud storage.',
			image: '/img/dropbox.png'
		},
		{
			name: 'Stripe',
			description: 'Manage payments and billing automation efficiently.',
			image: '/img/stripe.png'
		}
	];

	// Reviews data
	const reviews = [
		{
			name: 'Sarah Johnson',
			role: 'CEO, TechStart Inc',
			avatar: '/img/sarah-johnson.jpg',
			text: 'Incorvia transformed how we manage our business. The intuitive interface and powerful features have increased our productivity by 300%.'
		},
		{
			name: 'Michael Chen',
			role: 'Marketing Director, GrowthLab',
			avatar: '/img/michael-chen.jpg',
			text: 'Best investment we made this year. The integrations saved us countless hours and the support team is incredibly responsive.'
		},
		{
			name: 'Emily Rodriguez',
			role: 'Founder, CreativeHub',
			avatar: '/img/emily-rodriguez.jpg',
			text: 'The analytics features alone are worth the price. We can now make data-driven decisions with confidence.'
		},
		{
			name: 'David Thompson',
			role: 'Operations Manager, ScaleUp',
			avatar: '/img/david-thompson.jpg',
			text: 'Seamless onboarding and exceptional customer service. Our team was up and running in less than a day.'
		},
		{
			name: 'Lisa Wang',
			role: 'Product Lead, InnovateCo',
			avatar: '/img/lisa-wang.jpeg',
			text: "The automation tools have been a game-changer. We've reduced manual tasks by 70% and can focus on what matters."
		},
		{
			name: 'James Miller',
			role: 'Founder, Innovation Labs',
			avatar: '/img/james-miller.jpg',
			text: 'Exceptional platform that scales with your business. The feature set is comprehensive and the performance is consistently reliable.'
		},
		{
			name: 'Anna Garcia',
			role: 'Product Manager, NextGen Tech',
			avatar: '/img/anna-garcia.jpg',
			text: "Game-changing technology with an amazing user experience. Our team adopted it quickly and we're seeing results across all metrics."
		},
		{
			name: 'Robert Lee',
			role: 'CTO, BrightFuture Systems',
			avatar: '/img/robert-lee.jpeg',
			text: 'Highly customizable and robust. It integrates perfectly with our existing workflow and continues to impress our entire dev team.'
		},
		{
			name: 'Olivia Perez',
			role: 'Head of Design, Visionary Studio',
			avatar: '/img/olivia-perez.jpg',
			text: 'The UI is sleek and intuitive. Our clients love the results, and it’s become an essential part of our creative process.'
		}
	];

	let currentReviewIndex = 0;
	let reviewInterval;

	// Auto-play carousel
	function startReviewCarousel() {
		reviewInterval = setInterval(() => {
			currentReviewIndex = (currentReviewIndex + 3) % reviews.length;
		}, 5000); // Change review every 5 seconds
	}

	function stopReviewCarousel() {
		if (reviewInterval) {
			clearInterval(reviewInterval);
		}
	}

	function goToReview(index) {
		currentReviewIndex = index;
		stopReviewCarousel();
		startReviewCarousel();
	}

	// Start carousel when component mounts
	import { onMount, onDestroy } from 'svelte';

	onMount(() => {
		startReviewCarousel();
	});

	onDestroy(() => {
		stopReviewCarousel();
	});

	// Contact form state
	let contactForm = {
		firstName: '',
		lastName: '',
		email: '',
		phone: '',
		subject: 'general',
		message: ''
	};

	let isSubmitting = false;

	function handleContactSubmit() {
		isSubmitting = true;

		// Simulate form submission
		setTimeout(() => {
			console.log('Contact form submitted:', contactForm);
			alert("Thank you for your message! We'll get back to you within 24 hours.");

			// Reset form
			contactForm = {
				firstName: '',
				lastName: '',
				email: '',
				subject: 'general',
				message: ''
			};

			isSubmitting = false;
		}, 1000);
	}
</script>

<!-- Hero Section -->
<section class="hero">
	<div class="hero-content">
		<h1 class="hero-title">Inspire Change. Drive Results.</h1>
		<p class="hero-subtitle">
			Discover the power of our innovative platform that helps you achieve unprecedented growth and
			success in the digital age.
		</p>

		<!-- Button Container -->
		<div class="button-group">
			<a href="/start-trial" class="trial-btn">Start your free trial</a>
			<a href="/learn-more" class="view-btn">View Plans</a>
		</div>
	</div>
</section>

<!-- Features Section -->
<section class="section">
	<h2 class="section-title">Built for growth, ready to scale.</h2>
	<p class="section-description">
		Unlock your potential with powerful tools that streamline workflows, boost productivity, and
		drive results.
	</p>

	<div class="features-grid">
		{#each features as feature}
			<div class="feature-card">
				<div class="feature-icon">
					<Icon icon={feature.icon} width="32" height="32" />
				</div>
				<div class="feature-content">
					<h3 class="feature-title">{feature.title}</h3>
					<p class="feature-description">{feature.description}</p>
				</div>
			</div>
		{/each}
	</div>
</section>

<!-- Integrations Section -->
<section class="section">
	<h2 class="section-title">Seamlessly integrate with your favorite tools</h2>
	<p class="section-description">
		Connect Incorvia with the apps you already use. Our platform integrates with 100+ popular tools
		to streamline your workflow.
	</p>

	<div class="integrations-grid">
		{#each integrations as integration}
			<div class="integration-card">
				<div class="integration-image">
					<img src={integration.image} alt={integration.name} />
				</div>
				<div class="integration-content">
					<h3 class="integration-name">{integration.name}</h3>
					<p class="integration-description">{integration.description}</p>
				</div>
			</div>
		{/each}
	</div>

	<div class="integration-cta">
		<a href="/integrations" class="integration-link"
			>View all Integrations
			<Icon icon="mingcute:right-line" width="24" height="24" />
		</a>
	</div>
</section>

<!-- Reviews Section -->
<section class="section">
	<h2 class="section-title">Loved by closers</h2>
	<p class="section-description">
		Join thousands of satisfied customers who have<br />transformed their business with Incorvia.
	</p>

	<div class="reviews-container">
		<div class="review-carousel">
			<div class="review-slide {Math.floor(currentReviewIndex / 3) === 0 ? 'active' : ''}">
				{#each reviews.slice(0, 3) as review}
					<div class="review-card">
						<p class="review-text">{review.text}</p>
						<div class="review-author">
							<div class="author-avatar">
								<img src={review.avatar} alt={review.name} />
							</div>
							<div class="author-info">
								<div class="author-name">{review.name}</div>
								<div class="author-role">{review.role}</div>
							</div>
						</div>
					</div>
				{/each}
			</div>

			<div class="review-slide {Math.floor(currentReviewIndex / 3) === 1 ? 'active' : ''}">
				{#each reviews.slice(3, 6) as review}
					<div class="review-card">
						<p class="review-text">{review.text}</p>
						<div class="review-author">
							<div class="author-avatar">
								<img src={review.avatar} alt={review.name} />
							</div>
							<div class="author-info">
								<div class="author-name">{review.name}</div>
								<div class="author-role">{review.role}</div>
							</div>
						</div>
					</div>
				{/each}
			</div>

			<div class="review-slide {Math.floor(currentReviewIndex / 3) === 2 ? 'active' : ''}">
				{#each reviews.slice(6, 9) as review}
					<div class="review-card">
						<p class="review-text">"{review.text}"</p>
						<div class="review-author">
							<div class="author-avatar">
								<img src={review.avatar} alt={review.name} />
							</div>
							<div class="author-info">
								<div class="author-name">{review.name}</div>
								<div class="author-role">{review.role}</div>
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>

		<div class="review-dots">
			{#each [0, 3, 6] as slideStart, index}
				<button
					class="dot {Math.floor(currentReviewIndex / 3) === index ? 'active' : ''}"
					on:click={() => goToReview(slideStart)}
					aria-label="Go to slide {index + 1}"
				></button>
			{/each}
		</div>
	</div>
</section>

<!-- Pricing Section -->
<section class="section">
	<h2 class="section-title">Choose Your Plan</h2>
	<p class="section-description">
		Select the plan that best suits your business needs.<br />Start with our free trial and scale as
		you grow.
	</p>

	<div class="pricing-grid">
		<div class="pricing-card">
			<div class="plan-header">
				<h3 class="plan-name">Launch</h3>
				<div class="plan-divider"></div>
				<div class="plan-price-section">
					<div class="plan-starting">Starting at</div>
					<div class="plan-price">$19</div>
				</div>
				<div class="plan-divider"></div>
			</div>

			<div class="plan-includes">
				<h4 class="includes-title">What's included...</h4>
				<ul class="plan-features">
					<li>
						<span class="feature-dot"></span>
						Access to Core Features
					</li>
					<li>
						<span class="feature-dot"></span>
						1 User Account
					</li>
					<li>
						<span class="feature-dot"></span>
						Basic Reporting & Analytics
					</li>
					<li>
						<span class="feature-dot"></span>
						Email Support (Response in 48h)
					</li>
					<li>
						<span class="feature-dot"></span>
						5GB Cloud Storage
					</li>
					<li>
						<span class="feature-dot"></span>
						Standard Security
					</li>
				</ul>
			</div>
			<button class="plan-button">Get Started with Launch</button>
		</div>

		<div class="pricing-card">
			<div class="plan-header">
				<h3 class="plan-name">Scale</h3>
				<div class="plan-divider"></div>
				<div class="plan-price-section">
					<div class="plan-starting">Starting at</div>
					<div class="plan-price">$49</div>
				</div>
				<div class="plan-divider"></div>
			</div>

			<div class="plan-includes">
				<h4 class="includes-title">Everything on Launch +</h4>
				<ul class="plan-features">
					<li>
						<span class="feature-dot"></span>
						Up to 5 User Accounts
					</li>
					<li>
						<span class="feature-dot"></span>
						Advanced Reporting & Custom Dashboards
					</li>
					<li>
						<span class="feature-dot"></span>
						Priority Support (Response in 12h)
					</li>
					<li>
						<span class="feature-dot"></span>
						50GB Cloud Storage
					</li>
					<li>
						<span class="feature-dot"></span>
						Multi-Device Access & Sync
					</li>
					<li>
						<span class="feature-dot"></span>
						Enhanced Security & Two-Factor Authentication
					</li>
				</ul>
			</div>
			<button class="plan-button">Get Started with Scale</button>
		</div>

		<div class="pricing-card">
			<div class="plan-header">
				<h3 class="plan-name">Max</h3>
				<div class="plan-divider"></div>
				<div class="plan-price-section">
					<div class="plan-starting">Starting at</div>
					<div class="plan-price">$99</div>
				</div>
				<div class="plan-divider"></div>
			</div>

			<div class="plan-includes">
				<h4 class="includes-title">Everything on Scale +</h4>
				<ul class="plan-features">
					<li>
						<span class="feature-dot"></span>
						Unlimited Users
					</li>
					<li>
						<span class="feature-dot"></span>
						Dedicated Account Manager
					</li>
					<li>
						<span class="feature-dot"></span>
						24/7 Priority Support
					</li>
					<li>
						<span class="feature-dot"></span>
						Unlimited Cloud Storage
					</li>
					<li>
						<span class="feature-dot"></span>
						Custom API Access & Integrations
					</li>
					<li>
						<span class="feature-dot"></span>
						Exclusive AI-Powered Automation Tools
					</li>
					<li>
						<span class="feature-dot"></span>
						Enterprise-Grade Security & Compliance
					</li>
				</ul>
			</div>
			<button class="plan-button">Get Started with Max</button>
		</div>
	</div>
</section>

<!-- FAQ Section -->
<section class="section">
	<h2 class="section-title">Frequently Asked Questions</h2>
	<p class="section-description">
		These are the most commonly asked questions about Incorvia.<br />Can't find what you're looking
		for? <a href="/contact" class="underline">Chat to our friendly team!</a>
	</p>

	<div class="faq-buttons">
		<a href="/email-support" class="faq-button">
			<Icon icon="material-symbols:mail-outline-rounded" width="24" height="24" />
			Email Support
		</a>
		<a href="/call-us" class="faq-button">
			<Icon icon="solar:phone-linear" width="24" height="24" />
			Call Us
		</a>
		<a href="/live-chat" class="faq-button">
			<Icon icon="mynaui:chat" width="24" height="24" />
			Live Chat
		</a>
	</div>

	<div class="faq-container">
		{#each faqs as faq, index}
			<div class="faq-item">
				<button
					class="faq-question"
					on:click={() => toggleFaq(index)}
					aria-expanded={openFaqIndex === index}
				>
					<div class="faq-question-content">
						<div class="faq-question-icon">
							<Icon icon={faq.icon} width="20" height="20" />
						</div>
						<span>{faq.question}</span>
					</div>
					<div class="faq-icon {openFaqIndex === index ? 'rotated' : ''}">
						<Icon icon="mdi:chevron-down" width="24" height="24" />
					</div>
				</button>
				<div class="faq-answer {openFaqIndex === index ? 'open' : ''}">
					<div class="faq-answer-content">
						{faq.answer}
					</div>
				</div>
			</div>
		{/each}
	</div>
</section>

<!-- Contact Section -->
<section class="section">
	<h2 class="section-title">Contact our team</h2>
	<p class="section-description">
		Have any questions or need help scaling on our platform? We're here to help. Chat to our
		friendly team 24/7 and get onboarded in less than 5 minutes.
	</p>

	<div class="contact-container">
		<!-- Contact Form (Left - 60%) -->
		<form class="contact-form" on:submit|preventDefault={handleContactSubmit}>
			<div class="form-header">
				<h3 class="form-title">Send us a message</h3>
				<p class="form-subtitle">We'll get back to you within 24 hours</p>
			</div>

			<div class="form-grid">
				<!-- First Name & Last Name -->
				<div class="form-row">
					<div class="form-group">
						<label for="firstName">First name <span class="required">*</span></label>
						<input
							type="text"
							id="firstName"
							bind:value={contactForm.firstName}
							placeholder="First name"
							required
						/>
					</div>
					<div class="form-group">
						<label for="lastName">Last name <span class="required">*</span></label>
						<input
							type="text"
							id="lastName"
							bind:value={contactForm.lastName}
							placeholder="Last name"
							required
						/>
					</div>
				</div>

				<!-- Email & Phone -->
				<div class="form-group">
					<label for="email">Email <span class="required">*</span></label>
					<input
						type="email"
						id="email"
						bind:value={contactForm.email}
						placeholder="you@company.com"
						required
					/>
				</div>

				<div class="form-group">
					<label for="phone">Phone Number</label>
					<input
						type="tel"
						id="phone"
						bind:value={contactForm.phone}
						placeholder="(+65) 1234 5678"
					/>
				</div>

				<!-- Subject -->
				<div class="form-group full-width">
					<label for="subject">Subject <span class="required">*</span></label>
					<select id="subject" bind:value={contactForm.subject} required>
						<option value="">Select a subject</option>
						<option value="general">General Inquiry</option>
						<option value="sales">Sales Question</option>
						<option value="support">Technical Support</option>
						<option value="billing">Billing Issue</option>
						<option value="partnership">Partnership Opportunity</option>
						<option value="other">Other</option>
					</select>
				</div>

				<!-- Message -->
				<div class="form-group full-width">
					<label for="message">Message <span class="required">*</span></label>
					<textarea
						id="message"
						bind:value={contactForm.message}
						placeholder="Tell us how we can help you..."
						required
					></textarea>
				</div>
			</div>

			<div class="submit-section">
				<button type="submit" class="submit-button" disabled={isSubmitting}>
					<span>{isSubmitting ? 'Sending...' : 'Send Message'}</span>
				</button>
				<p class="privacy-notice">
					By submitting this form, you agree to our <a href="#">Privacy Policy</a> and
					<a href="#">Terms of Service</a>.
				</p>
			</div>
		</form>

		<!-- Contact Info (Right - 40%) -->
		<div class="contact-info-sidebar">
			<!-- Chat Section -->
			<div class="info-section">
				<h3 class="info-header">Chat with us</h3>
				<p class="info-subheader">Speak to our friendly team via live chat.</p>
				<div class="info-links">
					<a href="#" class="info-link">
						<Icon icon="mdi:message-text-outline" width="20" height="20" />
						<span>Start a live chat</span>
					</a>
					<a href="#" class="info-link">
						<Icon icon="material-symbols:mail-outline-rounded" width="20" height="20" />
						<span>Shoot us an email</span>
					</a>
					<a href="#" class="info-link">
						<Icon icon="prime:twitter" width="16" height="16" />
						<span>Message us on X</span>
					</a>
				</div>
			</div>

			<!-- Call Section -->
			<div class="info-section">
				<h3 class="info-header">Call us</h3>
				<p class="info-subheader">Call our team Mon-Fri from 8am to 5pm.</p>
				<div class="info-links">
					<a href="tel:+15551234567" class="info-link">
						<Icon icon="solar:phone-linear" width="20" height="20" />
						<span>(+65) 1234 5678</span>
					</a>
				</div>
			</div>

			<!-- Visit Section -->
			<div class="info-section">
				<h3 class="info-header">Visit us</h3>
				<p class="info-subheader">Chat to us in person at our Singapore HQ.</p>
				<div class="info-links">
					<a href="#" class="info-link">
						<Icon icon="tdesign:location" width="20" height="20" />
						<span>250 North Bridge Road<br />Singapore 179101</span>
					</a>
				</div>
			</div>
		</div>
	</div>
</section>

<style lang="scss">
	.hero {
		min-height: 120vh;
		display: flex;
		align-items: center;
		justify-content: center;
		text-align: center;
		position: relative;
	}

	.hero-content {
		max-width: 800px;
		padding: 2rem;
		z-index: 2;
	}

	.hero-title {
		font-size: 3rem;
		margin-bottom: 1.5rem;
		line-height: 1.2;
	}

	.hero-subtitle {
		font-size: 1.5rem;
		margin-bottom: 2.5rem;
		opacity: 0.95;
		font-weight: 300;
		line-height: 1.6;
	}

	.button-group {
		display: flex;
		gap: 1rem; /* space between buttons */
		justify-content: center;
	}

	.view-btn {
		color: white;
		background: black;
		padding: 0.75rem 1.5rem;
		border: 2px solid black;
		border-radius: 8px;
		font-size: 0.9rem;
		font-weight: bold;
		text-decoration: none;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			background-color 0.3s ease,
			color 0.3s ease;
	}

	.view-btn:hover {
		color: black;
		background: white;
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	.trial-btn {
		color: black;
		background: white;
		padding: 0.75rem 1.5rem;
		border: 2px solid black;
		border-radius: 8px;
		font-size: 0.9rem;
		font-weight: bold;
		text-decoration: none;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			background-color 0.3s ease,
			color 0.3s ease;
	}

	.trial-btn:hover {
		color: white;
		background: black;
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	.section {
		padding: 6rem 2rem;
		max-width: 1200px;
		margin: 0 auto;
	}

	.section-title {
		font-size: 3rem;
		font-weight: 700;
		text-align: center;
		margin-bottom: 1.5rem;
		background: black;
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.section-description {
		font-size: 1.3rem;
		text-align: center;
		color: #666;
		max-width: 800px;
		margin: 0 auto 4rem;
		line-height: 1.6;
	}

	.features-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 2rem;
		margin-top: 4rem;
		max-width: 1000px;
		margin-left: auto;
		margin-right: auto;
	}

	.feature-card {
		display: flex;
		gap: 1.5rem;
		padding: 2rem;
		background: white;
		border: 1px solid #e7e7e7;
		border-radius: 12px;
		transition: all 0.3s ease;
	}

	// .feature-card:hover {
	// 	transform: translateY(-5px);
	// 	box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
	// }

	.feature-icon {
		flex-shrink: 0;
		width: 60px;
		height: 60px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: #f5f5f5;
		border-radius: 12px;
		color: #333;
		align-self: flex-start;
		margin-top: 1.5rem;
	}

	.feature-content {
		flex: 1;
	}

	.feature-title {
		font-size: 1.3rem;
		font-weight: 700;
		color: #333;
		margin-bottom: 0.5rem;
	}

	.feature-description {
		font-size: 1rem;
		color: #666;
		line-height: 1.6;
	}

	.integrations-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
		margin-top: 4rem;
		max-width: 1200px;
		margin-left: auto;
		margin-right: auto;
	}

	.integration-card {
		display: flex;
		align-items: center;
		gap: 1.25rem;
		padding: 1.5rem;
		background: white;
		border: 1px solid #e7e7e7;
		border-radius: 12px;
		transition: all 0.3s ease;
		cursor: pointer;
	}

	.integration-card:hover {
		background: #f5f5f5;
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	.integration-image {
		flex-shrink: 0;
		width: 60px;
		height: 60px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: #f5f5f5;
		border-radius: 10px;
		overflow: hidden;
	}

	.integration-image img {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.integration-content {
		flex: 1;
	}

	.integration-name {
		font-size: 1.1rem;
		font-weight: 700;
		color: #333;
		margin-top: 0;
		margin-bottom: 0.35rem;
		transition: color 0.3s ease;
	}

	.integration-description {
		font-size: 0.9rem;
		color: #666;
		margin: 0;
		transition: color 0.3s ease;
	}

	.integration-cta {
		text-align: center;
		margin-top: 3rem;
	}

	.integration-link {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		color: #333;
		font-size: 1rem;
		font-weight: 600;
		text-decoration: none;
		padding: 0.75rem 1.5rem;
		border: 2px solid #333;
		border-radius: 8px;
		transition: all 0.3s ease;
	}

	.integration-link:hover {
		background: #333;
		color: white;
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 968px) {
		.integrations-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 768px) {
		.integrations-grid {
			grid-template-columns: 1fr;
		}

		.integration-card {
			padding: 1.25rem;
		}
	}

	.reviews-container {
		max-width: 1200px;
		margin: 0 auto;
		margin-top: 4rem;
	}

	.review-carousel {
		position: relative;
		min-height: 400px;
		overflow: hidden;
	}

	.review-slide {
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		opacity: 0;
		transform: translateX(100%);
		transition: all 0.6s ease;
		pointer-events: none;
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.review-slide.active {
		opacity: 1;
		transform: translateX(0);
		pointer-events: auto;
		position: relative;
	}

	.review-card {
		background: white;
		padding: 2rem;
		border-radius: 16px;
		border: 1px solid #e7e7e7;
		display: flex;
		flex-direction: column;
		height: auto;
	}

	.review-text {
		font-size: 1.05rem;
		line-height: 1.7;
		color: #333;
		margin-bottom: 1.5rem;
	}

	.review-author {
		display: flex;
		align-items: center;
		gap: 1rem;
		margin-top: auto;
	}

	.author-avatar {
		width: 50px;
		height: 50px;
		border-radius: 50%;
		overflow: hidden;
		background: #f5f5f5;
		flex-shrink: 0;
	}

	.author-avatar img {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.author-info {
		text-align: left;
	}

	.author-name {
		font-size: 1rem;
		font-weight: 700;
		color: #333;
		margin-bottom: 0.25rem;
	}

	.author-role {
		font-size: 0.85rem;
		color: #666;
	}

	.review-dots {
		display: flex;
		justify-content: center;
		gap: 0.75rem;
	}

	.dot {
		width: 12px;
		height: 12px;
		border-radius: 50%;
		background: #e0e0e0;
		border: none;
		cursor: pointer;
		transition: all 0.3s ease;
		padding: 0;
	}

	.dot.active {
		background: #333;
		width: 32px;
		border-radius: 6px;
	}

	.dot:hover {
		background: #666;
	}

	@media (max-width: 968px) {
		.review-slide {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 768px) {
		.review-slide {
			grid-template-columns: 1fr;
		}

		.review-card {
			padding: 1.5rem;
		}

		.review-text {
			font-size: 1rem;
		}

		.review-carousel {
			min-height: 350px;
		}
	}

	.pricing-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
		gap: 2rem;
		margin-top: 4rem;
		max-width: 1200px;
	}

	.pricing-card {
		display: flex;
		flex-direction: column;
		background: white;
		padding: 2.5rem 2rem;
		border-radius: 8px;
		transition: all 0.3s ease;
		border: 1px solid #e7e7e7;
		position: relative;
		text-align: left;
	}

	.plan-header {
		margin-bottom: 1.5rem;
	}

	.plan-name {
		font-size: 1.5rem;
		font-weight: 700;
		margin-bottom: 1rem;
		color: #333;
		text-align: left;
	}

	.plan-divider {
		height: 1px;
		background: linear-gradient(90deg, transparent, #e0e0e0, transparent);
		margin: 1rem 0;
	}

	.plan-price-section {
		text-align: left;
		margin: 1.5rem 0;
	}

	.plan-starting {
		font-size: 0.9rem;
		color: #666;
		margin-bottom: 0.5rem;
		font-weight: 500;
	}

	.plan-price {
		font-size: 2rem;
		font-weight: 700;
		background: black;
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		line-height: 1;
	}

	.plan-includes {
		flex: 1;
		margin-bottom: 2rem;
	}

	.includes-title {
		font-size: 1.1rem;
		font-weight: 600;
		color: #333;
		margin-bottom: 1rem;
		text-align: left;
	}

	.plan-features {
		list-style: none;
		padding: 0;
		margin: 0;
		text-align: left;
	}

	.plan-features li {
		display: flex;
		align-items: flex-start;
		gap: 0.75rem;
		margin-bottom: 0.75rem;
		color: #555;
		font-size: 0.95rem;
		line-height: 1.4;
	}

	.feature-dot {
		width: 8px;
		height: 8px;
		background: #555;
		border-radius: 50%;
		flex-shrink: 0;
		margin-top: 0.4rem;
	}

	.plan-button {
		width: 100%;
		padding: 1rem 2rem;
		border: 2px solid black;
		border-radius: 8px;
		font-size: 1rem;
		font-weight: 600;
		cursor: pointer;
		margin-top: auto;
		background: white;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease;
	}

	.plan-button:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	.plan-description,
	.plan-period,
	.free-trial {
		display: none;
	}

	@media (max-width: 768px) {
		.pricing-card.featured {
			transform: none;
		}

		.plan-price {
			font-size: 3rem;
		}

		.pricing-card {
			padding: 2rem 1.5rem;
		}
	}

	.underline {
		color: #666;
		text-decoration: underline;
	}

	.faq-buttons {
		display: flex;
		justify-content: center;
		gap: 1rem;
		margin: 2rem auto 4rem;
		flex-wrap: wrap;
	}

	.faq-button {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.75rem 1.5rem;
		border: 2px solid black;
		color: black;
		border-radius: 50px;
		text-decoration: none;
		font-weight: 500;
		font-size: 0.95rem;
		transition: all 0.3s ease;
	}

	.faq-button:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 768px) {
		.faq-buttons {
			flex-direction: column;
			align-items: stretch;
			max-width: 300px;
		}

		.faq-button {
			justify-content: center;
		}
	}

	.faq-container {
		max-width: 800px;
		margin: 0 auto;
		margin-top: 4rem;
	}

	.faq-item {
		background: #f5f5f5;
		border-radius: 15px;
		margin-bottom: 1rem;
		overflow: hidden;
		transition: all 0.3s ease;
	}

	.faq-question {
		width: 100%;
		padding: 2rem;
		background: none;
		border: none;
		text-align: left;
		cursor: pointer;
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 1.2rem;
		font-weight: 600;
		color: #333;
		transition: all 0.3s ease;
	}

	.faq-question-content {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.faq-question-icon {
		width: 40px;
		height: 40px;
		border: 2px solid #666;
		border-radius: 8px;
		display: flex;
		align-items: center;
		justify-content: center;
		color: #666;
		flex-shrink: 0;
		transition: all 0.3s ease;
	}

	.faq-icon {
		font-size: 1.5rem;
		color: #666;
		transition: transform 0.3s ease;
		flex-shrink: 0;
		margin-left: 1rem;
	}

	.faq-icon.rotated {
		transform: rotate(180deg);
	}

	.faq-answer {
		overflow: hidden;
		transition: all 0.3s ease;
		max-height: 0;
		padding: 0 2rem;
	}

	.faq-answer.open {
		max-height: 200px;
		padding: 0 2rem 2rem 2rem;
	}

	.faq-answer-content {
		color: #666;
		line-height: 1.7;
		font-size: 1.1rem;
		transform: translateY(-10px);
		opacity: 0;
		transition: all 0.3s ease 0.1s;
	}

	.faq-answer.open .faq-answer-content {
		transform: translateY(0);
		opacity: 1;
	}

	.contact-container {
		display: grid;
		grid-template-columns: 60% 1fr;
		gap: 3rem;
		max-width: 1400px;
		margin: 0 auto;
		margin-top: 4rem;
		align-items: start;
	}

	.contact-form {
		background: white;
		padding: 3rem;
		border-radius: 20px;
		border: 1px solid #e7e7e7;
	}

	.form-header {
		margin-bottom: 2.5rem;
	}

	.form-title {
		font-size: 1.8rem;
		font-weight: 700;
		margin-bottom: 0.5rem;
		color: #333;
	}

	.form-subtitle {
		color: #666;
		font-size: 1rem;
	}

	.form-grid {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.form-row {
		display: flex;
		gap: 1.5rem;
	}

	.form-group {
		flex: 1;
	}

	.form-group.full-width {
		width: 100%;
	}

	.form-group label {
		display: block;
		margin-bottom: 0.5rem;
		font-weight: 600;
		color: #333;
		font-size: 0.95rem;
	}

	.form-group label .required {
		color: #ef4444;
	}

	.form-group input,
	.form-group textarea,
	.form-group select {
		width: 100%;
		padding: 0.875rem 1rem;
		border: 2px solid #e7e7e7;
		border-radius: 8px;
		font-size: 0.95rem;
		transition: all 0.2s ease;
		background: white;
		font-family: inherit;
		box-sizing: border-box;
	}

	.form-group input:focus,
	.form-group textarea:focus,
	.form-group select:focus {
		outline: none;
		border-color: #333;
		box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.05);
	}

	.form-group select {
		cursor: pointer;
		appearance: none;
		background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='m6 8 4 4 4-4'/%3e%3c/svg%3e");
		background-position: right 0.75rem center;
		background-repeat: no-repeat;
		background-size: 1rem;
		padding-right: 2.5rem;
	}

	.form-group textarea {
		resize: vertical;
		min-height: 120px;
		line-height: 1.5;
	}

	.submit-section {
		margin-top: 2rem;
	}

	.submit-button {
		width: 100%;
		padding: 1rem 2rem;
		background: black;
		color: white;
		border: none;
		border-radius: 8px;
		font-size: 1rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s ease;
	}

	.submit-button:hover:not(:disabled) {
		transform: translateY(-5px);
		box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
	}

	.submit-button:disabled {
		opacity: 0.6;
		cursor: not-allowed;
	}

	.privacy-notice {
		margin-top: 1rem;
		font-size: 0.85rem;
		color: #666;
		text-align: center;
	}

	.privacy-notice a {
		color: black;
		text-decoration: underline;
	}

	/* Right Sidebar */
	.contact-info-sidebar {
		background: #fafafa;
		padding: 2.5rem;
		border-radius: 20px;
		border: 1px solid #e7e7e7;
		display: flex;
		flex-direction: column;
		gap: 2.5rem;
	}

	.info-section {
		padding-bottom: 2.5rem;
		border-bottom: 1px solid #e0e0e0;
	}

	.info-section:last-child {
		padding-bottom: 0;
		border-bottom: none;
	}

	.info-header {
		font-size: 1.3rem;
		font-weight: 700;
		color: #333;
		margin-bottom: 0.5rem;
	}

	.info-subheader {
		font-size: 0.95rem;
		color: #666;
		margin-bottom: 1.5rem;
		line-height: 1.5;
	}

	.info-links {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.info-link {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		color: #333;
		text-decoration: none;
		font-size: 0.95rem;
		padding: 0.5rem 0;
		border-bottom: 1px solid transparent;
		transition: all 0.2s ease;
	}

	.info-link:hover {
		color: black;
		border-bottom-color: black;
		padding-left: 0.5rem;
	}

	.info-link span {
		line-height: 1.4;
	}

	/* Responsive */
	@media (max-width: 1024px) {
		.contact-container {
			grid-template-columns: 1fr;
			gap: 2rem;
		}
	}

	@media (max-width: 768px) {
		.contact-form {
			padding: 2rem 1.5rem;
		}

		.contact-info-sidebar {
			padding: 2rem 1.5rem;
		}

		.form-row {
			flex-direction: column;
			gap: 1.5rem;
		}

		.phone-input-wrapper {
			flex-direction: column;
		}

		.country-code {
			width: 100%;
		}
	}

	@media (max-width: 1024px) {
		.contact-container {
			grid-template-columns: 1fr;
			gap: 3rem;
		}

		.contact-info {
			order: 2;
		}

		.contact-form {
			order: 1;
		}
	}

	@media (max-width: 968px) {
		.contact-container {
			grid-template-columns: 1fr;
			gap: 3rem;
		}

		.contact-form {
			padding: 2rem;
		}

		.form-group.form-row {
			grid-template-columns: 1fr;
		}
	}

	@media (max-width: 768px) {
		.hero-title {
			font-size: 2.5rem;
		}

		.hero-subtitle {
			font-size: 1.2rem;
		}

		.section {
			padding: 4rem 1rem;
		}

		.section-title {
			font-size: 2rem;
		}

		.features-grid {
			grid-template-columns: 1fr;
		}

		.pricing-grid {
			grid-template-columns: 1fr;
			gap: 2rem;
		}

		.pricing-card.featured {
			transform: none;
		}

		.pricing-card.featured:hover {
			transform: translateY(-10px);
		}

		.faq-question {
			padding: 1.5rem;
			font-size: 1.1rem;
		}

		.faq-answer.open {
			padding: 0 1.5rem 1.5rem 1.5rem;
		}

		.contact-container {
			gap: 2rem;
			margin-top: 3rem;
		}

		.contact-info {
			padding: 2rem 1.5rem;
		}

		.contact-form {
			padding: 2rem 1.5rem;
		}

		.form-group.form-row {
			grid-template-columns: 1fr;
			gap: 1rem;
		}

		.contact-info-title {
			font-size: 1.6rem;
		}

		.form-title {
			font-size: 1.5rem;
		}

		.submit-button {
			width: 100%;
			padding: 1.25rem 2rem;
		}
	}
</style>
