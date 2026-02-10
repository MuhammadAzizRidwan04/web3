<script>
	import { onMount } from 'svelte';
	
	let scrollY = $state(0);
	let isMenuOpen = $state(false);
	let activeSection = $state('home');
	
	const navigation = [
		{ name: 'Home', href: '#home' },
		{ name: 'About', href: '#about' },
		{ name: 'Skills', href: '#skills' },
		{ name: 'Projects', href: '#projects' },
		{ name: 'Experience', href: '#experience' },
		{ name: 'Contact', href: '#contact' }
	];
	
	const projects = [
		{
			id: 1,
			title: 'Cross-Chain DeFi Protocol',
			desc: 'Developed a multi-chain lending and borrowing platform with automated yield optimization strategies. Implemented cross-chain bridge integration and real-time price oracles.',
			tech: ['Solidity', 'Ethers.js', 'Hardhat', 'React', 'Chainlink'],
			year: '2024',
			image: 'https://images.unsplash.com/photo-1639762681485-074b7f938ba0?w=800&q=80',
			stats: { tvl: '$2.5M', users: '1,200+', chains: '5' }
		},
		{
			id: 2,
			title: 'NFT Marketplace Platform',
			desc: 'Built a comprehensive NFT marketplace with lazy minting, royalty mechanisms, and IPFS integration. Features include auction system, collection management, and advanced filtering.',
			tech: ['Next.js', 'Web3.js', 'IPFS', 'MongoDB', 'Solidity'],
			year: '2024',
			image: 'https://images.unsplash.com/photo-1620321023374-d1a68fbc720d?w=800&q=80',
			stats: { volume: '$800K', nfts: '5,000+', artists: '300+' }
		},
		{
			id: 3,
			title: 'DAO Governance System',
			desc: 'Created a decentralized autonomous organization with on-chain voting, proposal management, and token-weighted governance. Integrated Snapshot for off-chain voting.',
			tech: ['Solidity', 'TypeScript', 'Snapshot', 'Graph Protocol'],
			year: '2023',
			image: 'https://images.unsplash.com/photo-1639762681057-408e52192e55?w=800&q=80',
			stats: { members: '2,500+', proposals: '150+', treasury: '$1.2M' }
		},
		{
			id: 4,
			title: 'Token Launchpad',
			desc: 'Developed a fair launch platform with anti-bot protection, vesting schedules, and liquidity locking. Includes KYC integration and automated market maker.',
			tech: ['Solidity', 'React', 'Moralis', 'AWS'],
			year: '2023',
			image: 'https://images.unsplash.com/photo-1642104704074-907c0698cbd9?w=800&q=80',
			stats: { launches: '25+', raised: '$5M+', participants: '10K+' }
		},
		{
			id: 5,
			title: 'DeFi Staking Platform',
			desc: 'Implemented a multi-token staking protocol with flexible reward distribution and compound interest calculations. Features auto-compounding and reward boosters.',
			tech: ['Solidity', 'Vue.js', 'Ethers', 'Subgraph'],
			year: '2023',
			image: 'https://images.unsplash.com/photo-1621416894569-0f39ed31d247?w=800&q=80',
			stats: { staked: '$3M+', apy: '45%', pools: '12' }
		},
		{
			id: 6,
			title: 'Web3 Gaming Ecosystem',
			desc: 'Built blockchain infrastructure for a play-to-earn game with NFT integration, in-game marketplace, and token economics. Scalable architecture handling 100K+ daily transactions.',
			tech: ['Solidity', 'Polygon', 'Unity', 'Node.js'],
			year: '2022',
			image: 'https://images.unsplash.com/photo-1511512578047-dfb367046420?w=800&q=80',
			stats: { players: '50K+', transactions: '1M+', revenue: '$2M+' }
		}
	];
	
	const skills = [
		{ 
			category: 'Smart Contracts',
			items: [
				{ name: 'Solidity', level: 95, icon: '⟠' },
				{ name: 'Rust', level: 88, icon: '⚙' },
				{ name: 'Vyper', level: 75, icon: '🐍' },
			]
		},
		{ 
			category: 'Frameworks & Tools',
			items: [
				{ name: 'Hardhat', level: 93, icon: '⚒' },
				{ name: 'Foundry', level: 87, icon: '🔨' },
				{ name: 'Truffle', level: 85, icon: '🍫' },
			]
		},
		{ 
			category: 'Web3 Libraries',
			items: [
				{ name: 'Ethers.js', level: 94, icon: '📚' },
				{ name: 'Web3.js', level: 91, icon: '🌐' },
				{ name: 'Wagmi', level: 88, icon: '🔗' },
			]
		},
		{ 
			category: 'Frontend',
			items: [
				{ name: 'React/Next.js', level: 92, icon: '⚛' },
				{ name: 'Svelte/SvelteKit', level: 90, icon: '🔥' },
				{ name: 'TypeScript', level: 93, icon: '📘' },
			]
		}
	];
	
	const blockchains = [
		{ name: 'Ethereum', logo: 'https://cryptologos.cc/logos/ethereum-eth-logo.png' },
		{ name: 'Polygon', logo: 'https://cryptologos.cc/logos/polygon-matic-logo.png' },
		{ name: 'Solana', logo: 'https://cryptologos.cc/logos/solana-sol-logo.png' },
		{ name: 'Arbitrum', logo: 'https://cryptologos.cc/logos/arbitrum-arb-logo.png' },
		{ name: 'Optimism', logo: 'https://cryptologos.cc/logos/optimism-ethereum-op-logo.png' },
		{ name: 'Avalanche', logo: 'https://cryptologos.cc/logos/avalanche-avax-logo.png' },
	];
	
	const certifications = [
		{
			title: 'Smart Contract Security',
			issuer: 'OpenZeppelin',
			year: '2024',
			image: 'https://images.unsplash.com/photo-1563986768609-322da13575f3?w=400&q=80'
		},
		{
			title: 'DeFi Specialist',
			issuer: 'Consensys',
			year: '2023',
			image: 'https://images.unsplash.com/photo-1559526324-593bc073d938?w=400&q=80'
		},
		{
			title: 'Blockchain Architecture',
			issuer: 'IBM',
			year: '2023',
			image: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=400&q=80'
		}
	];
	
	onMount(() => {
		const handleScroll = () => {
			scrollY = window.scrollY;
			
			// Update active section based on scroll position
			const sections = navigation.map(nav => nav.href.slice(1));
			for (const section of sections) {
				const element = document.getElementById(section);
				if (element) {
					const rect = element.getBoundingClientRect();
					if (rect.top <= 100 && rect.bottom >= 100) {
						activeSection = section;
					}
				}
			}
		};
		
		window.addEventListener('scroll', handleScroll);
		return () => window.removeEventListener('scroll', handleScroll);
	});
	
	function scrollToSection(href) {
		isMenuOpen = false;
		const element = document.querySelector(href);
		if (element) {
			element.scrollIntoView({ behavior: 'smooth' });
		}
	}
</script>

<svelte:head>
	<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=5">
	<title>Muhammad Aziz Ridwan - Web3 Developer</title>
</svelte:head>

<div class="bg-white min-h-screen">
	<!-- Header Navigation -->
	<header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-200 transition-all {scrollY > 50 ? 'shadow-lg' : ''}">
		<nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-12">
			<div class="flex items-center justify-between h-16 sm:h-20">
				<!-- Logo -->
				<a href="#home" class="flex items-center gap-2 sm:gap-3 group">
					<div class="w-10 h-10 sm:w-12 sm:h-12 bg-gradient-to-br from-emerald-500 to-teal-600 rounded-lg flex items-center justify-center text-white font-bold text-lg sm:text-xl group-hover:scale-110 transition-transform">
						AR
					</div>
					<div class="hidden sm:block">
						<div class="font-bold text-base sm:text-lg text-gray-900">Aziz Ridwan</div>
						<div class="text-xs text-gray-600">Web3 Developer</div>
					</div>
				</a>
				
				<!-- Desktop Navigation -->
				<div class="hidden lg:flex items-center gap-8">
					{#each navigation as nav}
						<button
							onclick={() => scrollToSection(nav.href)}
							class="text-sm font-medium transition-colors relative group {activeSection === nav.href.slice(1) ? 'text-emerald-600' : 'text-gray-600 hover:text-gray-900'}"
						>
							{nav.name}
							<span class="absolute bottom-0 left-0 w-full h-0.5 bg-emerald-600 scale-x-0 group-hover:scale-x-100 transition-transform {activeSection === nav.href.slice(1) ? 'scale-x-100' : ''}"></span>
						</button>
					{/each}
				</div>
				
				<!-- CTA Button -->
				<a href="#contact" class="hidden lg:block px-6 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg font-medium transition-colors">
					Hire Me
				</a>
				
				<!-- Mobile Menu Button -->
				<button
					onclick={() => isMenuOpen = !isMenuOpen}
					class="lg:hidden p-2 text-gray-600 hover:text-gray-900"
					aria-label="Toggle menu"
				>
					<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						{#if isMenuOpen}
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
						{:else}
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
						{/if}
					</svg>
				</button>
			</div>
			
			<!-- Mobile Menu -->
			{#if isMenuOpen}
				<div class="lg:hidden py-4 border-t border-gray-200">
					{#each navigation as nav}
						<button
							onclick={() => scrollToSection(nav.href)}
							class="block w-full text-left px-4 py-3 text-gray-600 hover:bg-gray-50 hover:text-emerald-600 transition-colors {activeSection === nav.href.slice(1) ? 'text-emerald-600 bg-emerald-50' : ''}"
						>
							{nav.name}
						</button>
					{/each}
					<a href="#contact" class="block mx-4 mt-4 px-6 py-2.5 bg-emerald-600 text-white text-center rounded-lg font-medium">
						Hire Me
					</a>
				</div>
			{/if}
		</nav>
	</header>
	
	<!-- Hero Section -->
	<section id="home" class="pt-24 sm:pt-32 pb-12 sm:pb-20 px-4 sm:px-6 lg:px-12 bg-gradient-to-br from-gray-50 to-white">
		<div class="max-w-7xl mx-auto">
			<div class="grid lg:grid-cols-2 gap-8 sm:gap-12 items-center">
				<div>
					<div class="inline-block px-3 sm:px-4 py-1.5 sm:py-2 bg-emerald-100 text-emerald-700 rounded-full text-xs sm:text-sm font-semibold mb-4 sm:mb-6">
						Available for new projects
					</div>
					<h1 class="text-3xl sm:text-5xl md:text-6xl lg:text-7xl font-bold text-gray-900 mb-4 sm:mb-6 leading-tight">
						Muhammad<br/>
						<span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-600 to-teal-600">Aziz Ridwan</span>
					</h1>
					<p class="text-base sm:text-xl text-gray-600 mb-6 sm:mb-8 leading-relaxed">
						Web3 Developer specializing in smart contract development, DeFi protocols, and blockchain infrastructure. Building the decentralized future with secure and scalable solutions.
					</p>
					<div class="flex flex-col sm:flex-row gap-3 sm:gap-4 mb-8 sm:mb-12">
						<a href="#projects" class="px-6 sm:px-8 py-3 sm:py-4 bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg font-semibold transition-all hover:shadow-lg text-center">
							View Projects
						</a>
						<a href="#contact" class="px-6 sm:px-8 py-3 sm:py-4 border-2 border-gray-300 hover:border-emerald-600 text-gray-700 hover:text-emerald-600 rounded-lg font-semibold transition-all text-center">
							Get in Touch
						</a>
					</div>
					
					<!-- Stats -->
					<div class="grid grid-cols-3 gap-4 sm:gap-6 pt-6 sm:pt-8 border-t border-gray-200">
						<div>
							<div class="text-2xl sm:text-3xl font-bold text-emerald-600">15+</div>
							<div class="text-xs sm:text-sm text-gray-600 mt-1">Projects</div>
						</div>
						<div>
							<div class="text-2xl sm:text-3xl font-bold text-emerald-600">$5M+</div>
							<div class="text-xs sm:text-sm text-gray-600 mt-1">TVL Managed</div>
						</div>
						<div>
							<div class="text-2xl sm:text-3xl font-bold text-emerald-600">3+</div>
							<div class="text-xs sm:text-sm text-gray-600 mt-1">Years Exp.</div>
						</div>
					</div>
				</div>
				
				<div class="relative mt-8 lg:mt-0">
					<div class="relative z-10">
						<img 
							src="https://images.unsplash.com/photo-1639762681485-074b7f938ba0?w=800&q=80" 
							alt="Blockchain visualization" 
							class="rounded-2xl shadow-2xl w-full"
						/>
					</div>
					<div class="absolute -bottom-4 sm:-bottom-6 -right-4 sm:-right-6 w-full h-full bg-gradient-to-br from-emerald-500 to-teal-600 rounded-2xl -z-10"></div>
					<div class="absolute -top-4 sm:-top-6 -left-4 sm:-left-6 w-24 sm:w-32 h-24 sm:h-32 bg-emerald-200 rounded-full blur-2xl opacity-60"></div>
				</div>
			</div>
		</div>
	</section>
	
	<!-- About Section -->
	<section id="about" class="py-12 sm:py-20 px-4 sm:px-6 lg:px-12 bg-white">
		<div class="max-w-7xl mx-auto">
			<div class="text-center mb-10 sm:mb-16">
				<h2 class="text-3xl sm:text-4xl md:text-5xl font-bold text-gray-900 mb-4">About Me</h2>
				<div class="w-20 h-1 bg-emerald-600 mx-auto"></div>
			</div>
			
			<div class="grid lg:grid-cols-2 gap-8 sm:gap-12 items-center mb-12 sm:mb-16">
				<div class="order-2 lg:order-1">
					<h3 class="text-xl sm:text-2xl font-bold text-gray-900 mb-4">Passionate About Decentralization</h3>
					<p class="text-sm sm:text-base text-gray-600 mb-4 leading-relaxed">
						With over 3 years of experience in blockchain development, I specialize in creating secure, efficient, and scalable smart contracts. My expertise spans across multiple blockchain networks including Ethereum, Polygon, and Solana.
					</p>
					<p class="text-sm sm:text-base text-gray-600 mb-4 leading-relaxed">
						I've successfully delivered 15+ production-ready projects, managing over $5M in Total Value Locked (TVL) across various DeFi protocols. My focus is on writing clean, audited code that prioritizes security and user experience.
					</p>
					<p class="text-sm sm:text-base text-gray-600 leading-relaxed">
						When I'm not coding smart contracts, I contribute to open-source projects, write technical articles about Web3 development, and mentor aspiring blockchain developers.
					</p>
				</div>
				<div class="order-1 lg:order-2">
					<img 
						src="https://images.unsplash.com/photo-1551434678-e076c223a692?w=800&q=80" 
						alt="Developer workspace" 
						class="rounded-2xl shadow-xl w-full"
					/>
				</div>
			</div>
			
			<!-- Blockchain Platforms -->
			<div class="mt-12 sm:mt-16">
				<h3 class="text-xl sm:text-2xl font-bold text-gray-900 mb-6 sm:mb-8 text-center">Blockchain Platforms I Work With</h3>
				<div class="grid grid-cols-3 sm:grid-cols-3 lg:grid-cols-6 gap-4 sm:gap-8">
					{#each blockchains as chain}
						<div class="flex flex-col items-center gap-2 sm:gap-3 p-3 sm:p-4 bg-gray-50 rounded-xl hover:bg-white hover:shadow-lg transition-all group">
							<img src={chain.logo} alt={chain.name} class="w-12 h-12 sm:w-16 sm:h-16 object-contain group-hover:scale-110 transition-transform"/>
							<span class="text-xs sm:text-sm font-medium text-gray-700 text-center">{chain.name}</span>
						</div>
					{/each}
				</div>
			</div>
		</div>
	</section>
	
	<!-- Skills Section -->
	<section id="skills" class="py-12 sm:py-20 px-4 sm:px-6 lg:px-12 bg-gray-50">
		<div class="max-w-7xl mx-auto">
			<div class="text-center mb-10 sm:mb-16">
				<h2 class="text-3xl sm:text-4xl md:text-5xl font-bold text-gray-900 mb-4">Technical Skills</h2>
				<div class="w-20 h-1 bg-emerald-600 mx-auto mb-4"></div>
				<p class="text-sm sm:text-base text-gray-600 max-w-2xl mx-auto">
					Comprehensive expertise across the Web3 development stack
				</p>
			</div>
			
			<div class="grid md:grid-cols-2 gap-6 sm:gap-12 mb-12 sm:mb-16">
				{#each skills as skillGroup}
					<div class="bg-white rounded-2xl p-6 sm:p-8 shadow-lg">
						<h3 class="text-xl sm:text-2xl font-bold text-gray-900 mb-4 sm:mb-6 flex items-center gap-3">
							<span class="w-2 h-2 bg-emerald-600 rounded-full"></span>
							{skillGroup.category}
						</h3>
						<div class="space-y-4 sm:space-y-6">
							{#each skillGroup.items as skill}
								<div>
									<div class="flex items-center justify-between mb-2">
										<div class="flex items-center gap-2">
											<span class="text-xl sm:text-2xl">{skill.icon}</span>
											<span class="text-sm sm:text-base font-semibold text-gray-900">{skill.name}</span>
										</div>
										<span class="text-sm sm:text-base text-emerald-600 font-bold">{skill.level}%</span>
									</div>
									<div class="h-2 sm:h-3 bg-gray-200 rounded-full overflow-hidden">
										<div 
											class="h-full bg-gradient-to-r from-emerald-500 to-teal-600 rounded-full transition-all duration-1000"
											style="width: {skill.level}%"
										></div>
									</div>
								</div>
							{/each}
						</div>
					</div>
				{/each}
			</div>
			
			<!-- Certifications -->
			<div>
				<h3 class="text-xl sm:text-2xl font-bold text-gray-900 mb-6 sm:mb-8 text-center">Certifications & Achievements</h3>
				<div class="grid sm:grid-cols-2 md:grid-cols-3 gap-4 sm:gap-6">
					{#each certifications as cert}
						<div class="bg-white rounded-xl overflow-hidden shadow-lg hover:shadow-xl transition-shadow group">
							<div class="h-40 sm:h-48 overflow-hidden">
								<img src={cert.image} alt={cert.title} class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300"/>
							</div>
							<div class="p-4 sm:p-6">
								<h4 class="font-bold text-base sm:text-lg text-gray-900 mb-2">{cert.title}</h4>
								<p class="text-gray-600 text-sm mb-1">{cert.issuer}</p>
								<p class="text-emerald-600 text-sm font-semibold">{cert.year}</p>
							</div>
						</div>
					{/each}
				</div>
			</div>
		</div>
	</section>
	
	<!-- Projects Section -->
	<section id="projects" class="py-12 sm:py-20 px-4 sm:px-6 lg:px-12 bg-white">
		<div class="max-w-7xl mx-auto">
			<div class="text-center mb-10 sm:mb-16">
				<h2 class="text-3xl sm:text-4xl md:text-5xl font-bold text-gray-900 mb-4">Featured Projects</h2>
				<div class="w-20 h-1 bg-emerald-600 mx-auto mb-4"></div>
				<p class="text-sm sm:text-base text-gray-600 max-w-2xl mx-auto">
					A selection of my recent work in blockchain development and DeFi protocols
				</p>
			</div>
			
			<div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
				{#each projects as project}
					<div class="bg-white rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all group border border-gray-100">
						<div class="h-48 sm:h-56 overflow-hidden relative">
							<img 
								src={project.image} 
								alt={project.title} 
								class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
							/>
							<div class="absolute top-4 right-4 bg-white/90 backdrop-blur-sm px-3 py-1 rounded-full text-xs sm:text-sm font-semibold text-gray-700">
								{project.year}
							</div>
						</div>
						<div class="p-4 sm:p-6">
							<h3 class="text-lg sm:text-xl font-bold text-gray-900 mb-2 sm:mb-3 group-hover:text-emerald-600 transition-colors">
								{project.title}
							</h3>
							<p class="text-gray-600 text-sm mb-3 sm:mb-4 line-clamp-3">
								{project.desc}
							</p>
							
							<!-- Tech Stack -->
							<div class="flex flex-wrap gap-2 mb-3 sm:mb-4">
								{#each project.tech.slice(0, 3) as tech}
									<span class="px-2 sm:px-3 py-1 bg-emerald-50 text-emerald-700 text-xs font-medium rounded-full">
										{tech}
									</span>
								{/each}
								{#if project.tech.length > 3}
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-600 text-xs font-medium rounded-full">
										+{project.tech.length - 3}
									</span>
								{/if}
							</div>
							
							<!-- Stats -->
							<div class="grid grid-cols-3 gap-2 pt-3 sm:pt-4 border-t border-gray-100">
								{#each Object.entries(project.stats) as [key, value]}
									<div class="text-center">
										<div class="text-xs sm:text-sm font-bold text-gray-900">{value}</div>
										<div class="text-xs text-gray-500 uppercase">{key}</div>
									</div>
								{/each}
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</section>
	
	<!-- Experience Section -->
	<section id="experience" class="py-12 sm:py-20 px-4 sm:px-6 lg:px-12 bg-gray-50">
		<div class="max-w-7xl mx-auto">
			<div class="text-center mb-10 sm:mb-16">
				<h2 class="text-3xl sm:text-4xl md:text-5xl font-bold text-gray-900 mb-4">Work Experience</h2>
				<div class="w-20 h-1 bg-emerald-600 mx-auto"></div>
			</div>
			
			<div class="max-w-4xl mx-auto">
				<div class="relative">
					<!-- Timeline line -->
					<div class="absolute left-3 sm:left-8 top-0 bottom-0 w-0.5 bg-gray-300"></div>
					
					<div class="space-y-8 sm:space-y-12">
						<!-- Experience 1 -->
						<div class="relative pl-10 sm:pl-20">
							<div class="absolute left-1.5 sm:left-6 top-6 w-4 h-4 sm:w-5 sm:h-5 bg-emerald-600 rounded-full border-2 sm:border-4 border-white"></div>
							<div class="bg-white rounded-2xl p-4 sm:p-8 shadow-lg hover:shadow-xl transition-shadow">
								<div class="flex flex-col gap-2 mb-3 sm:mb-4">
									<div>
										<h3 class="text-lg sm:text-2xl font-bold text-gray-900 mb-1">Senior Smart Contract Developer</h3>
										<p class="text-sm sm:text-base text-emerald-600 font-semibold">DeFi Protocol Labs</p>
									</div>
									<div class="text-xs sm:text-sm text-gray-500 font-medium">2023 - Present</div>
								</div>
								<p class="text-sm sm:text-base text-gray-600 mb-3 sm:mb-4">
									Leading development of cross-chain DeFi protocols and smart contract security audits. Architected automated yield strategies managing $2M+ TVL across Ethereum, Polygon, and Arbitrum networks.
								</p>
								<div class="flex flex-wrap gap-2">
									<span class="px-2 sm:px-3 py-1 bg-emerald-50 text-emerald-700 text-xs sm:text-sm rounded-full">Solidity</span>
									<span class="px-2 sm:px-3 py-1 bg-emerald-50 text-emerald-700 text-xs sm:text-sm rounded-full">DeFi</span>
									<span class="px-2 sm:px-3 py-1 bg-emerald-50 text-emerald-700 text-xs sm:text-sm rounded-full">Security Audits</span>
								</div>
							</div>
						</div>
						
						<!-- Experience 2 -->
						<div class="relative pl-10 sm:pl-20">
							<div class="absolute left-1.5 sm:left-6 top-6 w-4 h-4 sm:w-5 sm:h-5 bg-gray-400 rounded-full border-2 sm:border-4 border-white"></div>
							<div class="bg-white rounded-2xl p-4 sm:p-8 shadow-lg hover:shadow-xl transition-shadow">
								<div class="flex flex-col gap-2 mb-3 sm:mb-4">
									<div>
										<h3 class="text-lg sm:text-2xl font-bold text-gray-900 mb-1">Blockchain Developer</h3>
										<p class="text-sm sm:text-base text-emerald-600 font-semibold">NFT Marketplace Startup</p>
									</div>
									<div class="text-xs sm:text-sm text-gray-500 font-medium">2022 - 2023</div>
								</div>
								<p class="text-sm sm:text-base text-gray-600 mb-3 sm:mb-4">
									Built full-stack NFT marketplace with IPFS integration. Developed ERC-721 and ERC-1155 smart contracts with gas optimization achieving 40% reduction in transaction costs.
								</p>
								<div class="flex flex-wrap gap-2">
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-700 text-xs sm:text-sm rounded-full">NFT</span>
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-700 text-xs sm:text-sm rounded-full">IPFS</span>
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-700 text-xs sm:text-sm rounded-full">Next.js</span>
								</div>
							</div>
						</div>
						
						<!-- Experience 3 -->
						<div class="relative pl-10 sm:pl-20">
							<div class="absolute left-1.5 sm:left-6 top-6 w-4 h-4 sm:w-5 sm:h-5 bg-gray-400 rounded-full border-2 sm:border-4 border-white"></div>
							<div class="bg-white rounded-2xl p-4 sm:p-8 shadow-lg hover:shadow-xl transition-shadow">
								<div class="flex flex-col gap-2 mb-3 sm:mb-4">
									<div>
										<h3 class="text-lg sm:text-2xl font-bold text-gray-900 mb-1">Junior Solidity Developer</h3>
										<p class="text-sm sm:text-base text-emerald-600 font-semibold">Web3 Development Agency</p>
									</div>
									<div class="text-xs sm:text-sm text-gray-500 font-medium">2021 - 2022</div>
								</div>
								<p class="text-sm sm:text-base text-gray-600 mb-3 sm:mb-4">
									Contributed to various DeFi projects and token launches. Gained expertise in Hardhat, testing frameworks, and blockchain integration. Completed 10+ successful project deployments.
								</p>
								<div class="flex flex-wrap gap-2">
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-700 text-xs sm:text-sm rounded-full">Hardhat</span>
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-700 text-xs sm:text-sm rounded-full">Testing</span>
									<span class="px-2 sm:px-3 py-1 bg-gray-100 text-gray-700 text-xs sm:text-sm rounded-full">Smart Contracts</span>
								</div>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>
	
	<!-- Contact Section -->
	<section id="contact" class="py-12 sm:py-20 px-4 sm:px-6 lg:px-12 bg-white">
		<div class="max-w-7xl mx-auto">
			<div class="text-center mb-10 sm:mb-16">
				<h2 class="text-3xl sm:text-4xl md:text-5xl font-bold text-gray-900 mb-4">Let's Work Together</h2>
				<div class="w-20 h-1 bg-emerald-600 mx-auto mb-4"></div>
				<p class="text-sm sm:text-base text-gray-600 max-w-2xl mx-auto">
					Interested in collaborating on Web3 projects? Have a smart contract that needs auditing? Let's discuss how we can build something amazing together.
				</p>
			</div>
			
			<div class="grid lg:grid-cols-2 gap-8 sm:gap-12">
				<!-- Contact Info -->
				<div>
					<div class="bg-gradient-to-br from-emerald-500 to-teal-600 rounded-2xl p-6 sm:p-8 text-white mb-6 sm:mb-8">
						<h3 class="text-xl sm:text-2xl font-bold mb-4 sm:mb-6">Get in Touch</h3>
						<div class="space-y-3 sm:space-y-4">
							<a href="mailto:kangziz356@gmail.com" class="flex items-center gap-3 sm:gap-4 hover:translate-x-2 transition-transform">
								<div class="w-10 h-10 sm:w-12 sm:h-12 bg-white/20 rounded-lg flex items-center justify-center flex-shrink-0">
									<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
									</svg>
								</div>
								<div class="min-w-0">
									<div class="text-xs sm:text-sm opacity-80">Email</div>
									<div class="text-sm sm:text-base font-semibold truncate">kangziz356@gmail.com</div>
								</div>
							</a>
							
							<a href="tel:+6281234567890" class="flex items-center gap-3 sm:gap-4 hover:translate-x-2 transition-transform">
								<div class="w-10 h-10 sm:w-12 sm:h-12 bg-white/20 rounded-lg flex items-center justify-center flex-shrink-0">
									<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
									</svg>
								</div>
								<div class="min-w-0">
									<div class="text-xs sm:text-sm opacity-80">Phone</div>
									<div class="text-sm sm:text-base font-semibold">+62 812 3456 7890</div>
								</div>
							</a>
							
							<div class="flex items-center gap-3 sm:gap-4">
								<div class="w-10 h-10 sm:w-12 sm:h-12 bg-white/20 rounded-lg flex items-center justify-center flex-shrink-0">
									<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
									</svg>
								</div>
								<div class="min-w-0">
									<div class="text-xs sm:text-sm opacity-80">Location</div>
									<div class="text-sm sm:text-base font-semibold">DIY Yogyakarta, Indonesia</div>
								</div>
							</div>
						</div>
					</div>
					
					<!-- Social Links -->
					<div>
						<h3 class="text-lg sm:text-xl font-bold text-gray-900 mb-3 sm:mb-4">Follow Me</h3>
						<div class="flex gap-3 sm:gap-4">
							<a href="https://github.com/azizridwan" class="w-10 h-10 sm:w-12 sm:h-12 bg-gray-100 hover:bg-emerald-600 rounded-lg flex items-center justify-center text-gray-700 hover:text-white transition-all" aria-label="GitHub">
								<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
							</a>
							<a href="https://twitter.com/azizridwan" class="w-10 h-10 sm:w-12 sm:h-12 bg-gray-100 hover:bg-emerald-600 rounded-lg flex items-center justify-center text-gray-700 hover:text-white transition-all" aria-label="Twitter">
								<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M23 3a10.9 10.9 0 01-3.14 1.53 4.48 4.48 0 00-7.86 3v1A10.66 10.66 0 013 4s-4 9 5 13a11.64 11.64 0 01-7 2c9 5 20 0 20-11.5a4.5 4.5 0 00-.08-.83A7.72 7.72 0 0023 3z"/></svg>
							</a>
							<a href="https://linkedin.com/in/azizridwan" class="w-10 h-10 sm:w-12 sm:h-12 bg-gray-100 hover:bg-emerald-600 rounded-lg flex items-center justify-center text-gray-700 hover:text-white transition-all" aria-label="LinkedIn">
								<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
							</a>
							<a href="https://t.me/azizridwan" class="w-10 h-10 sm:w-12 sm:h-12 bg-gray-100 hover:bg-emerald-600 rounded-lg flex items-center justify-center text-gray-700 hover:text-white transition-all" aria-label="Telegram">
								<svg class="w-5 h-5 sm:w-6 sm:h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/></svg>
							</a>
						</div>
					</div>
				</div>
				
				<!-- Contact Form -->
				<div class="bg-gray-50 rounded-2xl p-6 sm:p-8">
					<h3 class="text-xl sm:text-2xl font-bold text-gray-900 mb-4 sm:mb-6">Send Message</h3>
					<form class="space-y-4 sm:space-y-6">
						<div>
							<label class="block text-sm font-semibold text-gray-700 mb-2">Your Name</label>
							<input 
								type="text" 
								class="w-full px-4 py-2.5 sm:py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-emerald-500 focus:border-transparent outline-none transition-all text-sm sm:text-base"
								placeholder="John Doe"
							/>
						</div>
						<div>
							<label class="block text-sm font-semibold text-gray-700 mb-2">Email Address</label>
							<input 
								type="email" 
								class="w-full px-4 py-2.5 sm:py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-emerald-500 focus:border-transparent outline-none transition-all text-sm sm:text-base"
								placeholder="john@example.com"
							/>
						</div>
						<div>
							<label class="block text-sm font-semibold text-gray-700 mb-2">Subject</label>
							<input 
								type="text" 
								class="w-full px-4 py-2.5 sm:py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-emerald-500 focus:border-transparent outline-none transition-all text-sm sm:text-base"
								placeholder="Project Inquiry"
							/>
						</div>
						<div>
							<label class="block text-sm font-semibold text-gray-700 mb-2">Message</label>
							<textarea 
								rows="4" 
								class="w-full px-4 py-2.5 sm:py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-emerald-500 focus:border-transparent outline-none transition-all resize-none text-sm sm:text-base"
								placeholder="Tell me about your project..."
							></textarea>
						</div>
						<button 
							type="submit" 
							class="w-full py-3 sm:py-4 bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-lg transition-all hover:shadow-lg text-sm sm:text-base"
						>
							Send Message
						</button>
					</form>
				</div>
			</div>
		</div>
	</section>
	
	<!-- Footer -->
	<footer class="py-6 sm:py-8 px-4 sm:px-6 lg:px-12 bg-gray-900 text-white">
		<div class="max-w-7xl mx-auto">
			<div class="flex flex-col md:flex-row justify-between items-center gap-4">
				<div class="text-center md:text-left">
					<p class="text-sm text-gray-400">© 2024 Muhammad Aziz Ridwan. All rights reserved.</p>
				</div>
				<div class="flex gap-4 sm:gap-6 text-xs sm:text-sm text-gray-400">
					<a href="#" class="hover:text-emerald-400 transition-colors">Privacy Policy</a>
					<a href="#" class="hover:text-emerald-400 transition-colors">Terms of Service</a>
				</div>
			</div>
		</div>
	</footer>
</div>