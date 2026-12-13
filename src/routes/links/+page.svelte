<script lang="ts">
	import { resolve } from '$app/paths';
	import Seo from '#lib/components/Seo.svelte';
	import { focus, site, socials } from '#lib/data/site.ts';
	import { media } from '#lib/media.ts';

	type LinkCard = {
		label: string;
		href: string;
		subtitle: string;
		icon: 'portfolio' | 'linkedin' | 'github' | 'instagram' | 'email';
		external?: boolean;
	};

	const subtitles: Record<string, string> = {
		LinkedIn: 'linkedin.com/in/toan-do-ece',
		GitHub: 'github.com/Rubey4112',
		Instagram: '@toan.do.engineering'
	};

	const links: LinkCard[] = [
		{
			label: 'Portfolio',
			href: resolve('/'),
			subtitle: 'rubey4112.github.io',
			icon: 'portfolio'
		},
		...socials.map((link) => ({
			label: link.label,
			href: link.href,
			subtitle: subtitles[link.label] ?? link.href,
			icon: link.label.toLowerCase() as LinkCard['icon'],
			external: true
		})),
		{
			label: 'Email',
			href: `mailto:${site.email}`,
			subtitle: site.email,
			icon: 'email'
		}
	];

	const vcard = [
		'BEGIN:VCARD',
		'VERSION:3.0',
		`FN:${site.name}`,
		`ORG:${site.school}`,
		`TITLE:${site.standing} ${site.degree} student`,
		`EMAIL;TYPE=INTERNET:${site.email}`,
		`URL:${site.url}/`,
		...socials.map((link) => `URL:${link.href}`),
		`NOTE:${focus.join(', ')}`,
		'END:VCARD'
	].join('\r\n');

	const vcardHref = `data:text/vcard;charset=utf-8,${encodeURIComponent(vcard)}`;
</script>

<Seo
	title="{site.name} | Links"
	description="Links for Toan Do, a junior electrical engineering student at George Mason University."
/>

<div class="wrap links-page">
	<section class="links-card" aria-labelledby="links-heading">
		<div class="links-cover" aria-hidden="true">
			<p class="links-cover-name">{site.name}</p>
			<p class="links-cover-tag">Electrical engineering</p>
		</div>

		<img
			class="links-avatar"
			src={media(site.portrait.src)}
			width={site.portrait.width}
			height={site.portrait.height}
			alt={site.portrait.alt}
		/>

		<div class="links-profile">
			<h1 id="links-heading">{site.name}</h1>
			<p class="links-tagline">Designing robots, circuit boards, and embedded systems.</p>
			<div class="links-meta">
				<p>{site.standing} {site.degree} student</p>
				<p>{site.school} · Expected {site.expectedShort}</p>
			</div>

			<ul class="links-chips" aria-label="Focus">
				{#each focus as item (item)}
					<li>{item}</li>
				{/each}
			</ul>

			<div class="links-actions">
				<a class="links-save" href={vcardHref} download="toan-do.vcf">Save Contact</a>
				<a class="links-email-action" href="mailto:{site.email}" aria-label="Email {site.name}">
					<svg viewBox="0 0 24 24" aria-hidden="true" focusable="false">
						<path
							d="M4 6h16a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1Zm8 6.4L5.2 8h13.6L12 12.4Z"
						/>
					</svg>
				</a>
			</div>

			<ul class="links-list">
				{#each links as link (link.href)}
					<li>
						<a
							class="links-item"
							href={link.href}
							rel={link.external ? 'me noopener noreferrer' : undefined}
						>
							<span class="links-icon links-icon--{link.icon}" aria-hidden="true">
								{#if link.icon === 'portfolio'}
									<svg viewBox="0 0 24 24" focusable="false">
										<circle
											cx="12"
											cy="12"
											r="8.5"
											fill="none"
											stroke="currentColor"
											stroke-width="1.8"
										/>
										<path
											d="M3.5 12h17M12 3.5c2.4 2.3 3.6 5.2 3.6 8.5S14.4 18.2 12 20.5c-2.4-2.3-3.6-5.2-3.6-8.5S9.6 5.8 12 3.5Z"
											fill="none"
											stroke="currentColor"
											stroke-width="1.8"
										/>
									</svg>
								{:else if link.icon === 'linkedin'}
									<span class="links-icon-text">in</span>
								{:else if link.icon === 'github'}
									<span class="links-icon-text">GH</span>
								{:else if link.icon === 'instagram'}
									<svg viewBox="0 0 24 24" focusable="false">
										<rect
											x="4"
											y="4"
											width="16"
											height="16"
											rx="4.5"
											fill="none"
											stroke="currentColor"
											stroke-width="1.8"
										/>
										<circle
											cx="12"
											cy="12"
											r="3.6"
											fill="none"
											stroke="currentColor"
											stroke-width="1.8"
										/>
										<circle cx="17.2" cy="6.8" r="1.15" fill="currentColor" />
									</svg>
								{:else}
									<svg viewBox="0 0 24 24" focusable="false">
										<path
											d="M4 6h16a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1Zm8 6.4L5.2 8h13.6L12 12.4Z"
											fill="currentColor"
										/>
									</svg>
								{/if}
							</span>
							<span class="links-item-text">
								<span class="links-item-label">{link.label}</span>
								<span class="links-item-subtitle">{link.subtitle}</span>
							</span>
							<span class="links-arrow" aria-hidden="true">›</span>
						</a>
					</li>
				{/each}
			</ul>
		</div>
	</section>
</div>
