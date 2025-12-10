<script setup lang="ts">
// import { onMounted } from "vue";
// import Parallax from 'parallax-js'

// onMounted(() => {
// const scene = document.getElementById('scene')
// if (scene) {
// new Parallax(scene)
// }
// })
</script>

<template>
<div class="main">
	<section class="bg-white" style="position: fixed; top: 0; width: 100%; z-index: 10; background: white; border-bottom: 1px solid #e9ecef;">
		<div class="container">
			<header class="d-flex justify-content-center">
				<ul class="nav nav-pills">
				<li class="nav-item">
					<a href="#home" class="nav-link" aria-current="page">Home</a>
				</li>
				<li class="nav-item"><a href="#services" class="nav-link">微服務</a></li>
				<li class="nav-item"><a href="#ginova" class="nav-link">Ginova</a></li>
				<li class="nav-item"><a href="#estella" class="nav-link">Estella</a></li>
				<li class="nav-item"><a href="#architecture" class="nav-link">Architecture</a></li>
				<li class="nav-item"><a href="#efficiency" class="nav-link">開發效率</a></li>
				<li class="nav-item"><a href="#future" class="nav-link">未來期望</a></li>
				</ul>
			</header>
		</div>
	</section>
	<section id="home" class="full-height border-0">
		<div class="container text-center">
			<div class="hero-logo mb-4">
				<i class="fas fa-gem fa-5x text-primary"></i>
			</div>
			<h1 class="display-4">Estella Framework</h1>
			<p class="lead">Connect with Ginova - A scalable framework for building Services.</p>
			<a class="btn btn-primary btn-lg" href="#services" role="button">Learn more</a>
		</div>
	</section>
	<section id="services" class="full-height">
		<div class="container">
			<h2 class="text-center mb-4">Micro Services</h2>
			<p class="text-center">目前已經建置的微服務如下</p>
			<div class="row">
				<div class="col-md-4 text-center">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-lock fa-3x mb-3 text-primary"></i>
							<h4 class="mb-3">Auth Service</h4>
							<p class="mt-3">驗證使用者身份，與處理授權</p>
						</div>
					</div>
				</div>
				<div class="col-md-4 text-center">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-envelope fa-3x mb-3 text-primary"></i>
							<h4 class="mb-3">Mail Service</h4>
							<p class="mt-3">發送電子郵件服務</p>
						</div>
					</div>
				</div>
				<div class="col-md-4 text-center">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-file-pdf fa-3x mb-3 text-primary"></i>
							<h4 class="mb-3">PDF Service</h4>
							<p class="mt-3">生成和處理PDF文件</p>
						</div>
					</div>
				</div>
				<div class="col-md-4 text-center">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-database fa-3x mb-3 text-primary"></i>
							<h4 class="mb-3">Database</h4>
							<p class="mt-3">資料庫</p>
						</div>
					</div>
				</div>
				<div class="col-md-4 text-center">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-comments fa-3x mb-3 text-primary"></i>
							<h4 class="mb-3">RabbitMQ</h4>
							<p class="mt-3">消息隊列服務</p>
						</div>
					</div>
				</div>
				<div class="col-md-4 text-center">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-star fa-3x mb-3 text-primary"></i>
							<h4 class="mb-3">Others</h4>
							<p class="mt-3">其他服務</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="ginova" class="full-height">
		<div class="container">
			<h2 class="text-center mb-4">Ginova</h2>
			<div class="row text-center">
				<div class="col-md-3">
					<div class="card border-0">
						<div class="card-body text-secondary">
							<i class="fas fa-lock fa-2x mb-3"></i>
							<h3 class="fs-5">Auth Service</h3>
						</div>
					</div>
					<div class="card border-0">
						<div class="card-body text-secondary">
							<i class="fas fa-envelope fa-2x mb-3"></i>
							<h3 class="fs-5">Mail Service</h3>
						</div>
					</div>
					<div class="card border-0">
						<div class="card-body text-secondary">
							<i class="fas fa-file-pdf fa-2x mb-3"></i>
							<h3 class="fs-5">PDF Service</h3>
						</div>
					</div>
				</div>
				<div class="col-md-6 text-center d-flex flex-column align-items-center justify-content-center" style="min-height: 300px;">
					<div class="icon-background">
						<div class="icon-line line-1"></div>
						<div class="icon-line line-2"></div>
						<div class="icon-line line-3"></div>
						<div class="icon-line line-4"></div>
						<div class="icon-line line-5"></div>
						<div class="icon-line line-6"></div>
						<i class="fas fa-gem fa-5x mb-3 text-primary" style="position: relative; z-index: 1;"></i>
					</div>
					<div class="mt-5">
						<p>Ginova 是一個用於「構建模組化」和「可擴展網頁應用程式」的核心。</p>
						<p>主要提供「微服務連接的套件」與「共用元件」，促進開發效率和應用程式的可維護性。</p>
					</div>
				</div>
				<div class="col-md-3">
					<div class="card border-0">
						<div class="card-body text-secondary">
							<i class="fas fa-database fa-2x mb-3"></i>
							<h3 class="fs-5">Database</h3>
						</div>
					</div>
					<div class="card border-0">
						<div class="card-body text-secondary">
							<i class="fas fa-comments fa-2x mb-3"></i>
							<h3 class="fs-5">RabbitMQ</h3>
						</div>
					</div>
					<div class="card border-0">
						<div class="card-body text-secondary">
							<i class="fas fa-star fa-2x mb-3"></i>
							<h3 class="fs-5">Others</h3>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="ginova-detail" class="full-height">
		<div class="container text-center">
			<div class="row">
				<div class="col-md-3">
  					<i class="fas fa-gem fa-5x mb-3"></i>
					<h3>Ginova</h3>
				</div>
				<div class="col-md-9">
					<div class="row">
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Auth</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										與Auth服務整合，提供完整的使用者驗證與授權功能，確保應用程式的安全性。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Mail</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										與Mail服務整合，輕鬆實現電子郵件的發送功能，提升應用程式的互動性。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">PDF</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										與PDF服務整合，方便地生成和處理PDF文件，滿足各種業務需求。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Validation</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										驗證輸入資料的正確性，確保應用程式的穩定運行。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Logger</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										提供日誌記錄功能，方便追蹤和調試應用程式。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Response</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										統一API回應格式，提升前後端溝通效率。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Storage</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										提供統一的儲存服務，方便管理和存取各種資料。
									</p>
								</div>
							</div>
						</div>
						<div class="col-md-4">
							<div class="card">
								<div class="card-header">
									<h5 class="card-title">Others</h5>
								</div>
								<div class="card-body">
									<p class="card-text">
										持續提供更多功能模組，滿足不同應用場景的需求。
									</p>
								</div>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="estella" class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">Estella Framework</h2>
				<p>Estella 則是建構在Ginova之上，提供更高層次的應用框架。</p>
				<p>各個服務的需求，會在Estella所規劃的架構與流程中被整合與管理。</p>
			</div>
			<!-- <div class="box">gradient</div> -->
			<div class="row">
				<div class="col-12">
					<!-- About Estella Framework -->
					<div class="hero-logo hero-logo-lg hero-logo-rainbow  mb-4">
						<i class="fas fa-gem fa-5x text-primary"></i>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="architecture" class="full-height">
		<div class="container">
			<h2 class="text-center mb-4">Estella Architecture</h2>
			
			<div class="row">
				<div class="col-md-3">
					<div class="hero-logo hero-logo-lg mb-4">
						<i class="fas fa-gem fa-5x text-primary"></i>
					</div>
				</div>
				<div class="col-md-8 offset-md-1">
					<div class="architecture">
						<div class="row w-100 text-center">
							<div class="col-12">
								<div class="border py-3">Client</div>
							</div>
							<div class="col-12">
								<div class="row">
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-down"></i>
											</div>
											<div class="">Request</div>
										</div>
									</div>
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-up"></i>
											</div>
											<div class="">Response</div>
										</div>
									</div>
								</div>
							</div>
							<div class="col-12">
								<div class="row">
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-down"></i>
											</div>
											<div class="">Router</div>
										</div>
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-down"></i>
											</div>
											<div class="">Middleware</div>
										</div>
									</div>
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-up"></i>
											</div>
											<div class="">Serializer</div>
										</div>
									</div>
								</div>
							</div>
							<div class="col-12">
								<div class="row">
									<div class="col-6 text-center">
										<div class="arrow-style1">
											<i class="fa-solid fa-angle-down"></i>
										</div>
									</div>
									<div class="col-6 text-center">
										<div class="arrow-style1">
											<i class="fa-solid fa-angle-up"></i>
										</div>
									</div>
								</div>
							</div>
							<div class="col-12">
								<div class="border py-3">Controller</div>
							</div>
							<div class="col-12">
								<div class="border border-top-0 py-3 position-relative">
									<div class="arrow-top">
										<i class="fa-solid fa-sort fa-xs"></i>
									</div>
									<div class="">Repository</div>
								</div>
							</div>
							<div class="col-12">
								<div class="row">
									<div class="col-8">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-sort fa-xs"></i>
											</div>
											<div class="">Model</div>
										</div>
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-sort fa-xs"></i>
											</div>
											<div class="">Database</div>
										</div>
									</div>

									<div class="col-4">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-up"></i>
											</div>
											<div class="">Console <br>/<br> Scheduler</div>
										</div>
									</div>
								</div>
							</div>
						</div>

					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="efficiency" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4">開發效率</h2>
			<p class="lead">引入Estella Framework後，開發效率可加快50%，大幅加快專案開發時程。</p>
			<div class="row mt-4">
				<div class="col-md-4">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-clock fa-3x mb-3 text-primary"></i>
							<h4>縮短開發時間</h4>
							<p>透過預建模組和微服務整合，減少重複開發，專案開發時程可縮短30-50%。</p>
						</div>
					</div>
				</div>
				<div class="col-md-4">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-cogs fa-3x mb-3 text-primary"></i>
							<h4>模組化架構</h4>
							<p>採用模組化設計，易於維護和擴展，降低後續修改成本，提升整體開發效率。</p>
						</div>
					</div>
				</div>
				<div class="col-md-4">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-users fa-3x mb-3 text-primary"></i>
							<h4>團隊協作</h4>
							<p>統一的框架標準和元件，促進團隊協作，減少溝通成本，加速專案進度。</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="future" class="full-height">
		<div class="container text-center">
			<h2 class="text-center my-4">未來期望</h2>
			<p class="text-center lead mb-5">展望未來，Estella Framework將持續創新，整合更多先進技術，提供更強大的開發工具和生態系統。</p>
			<div class="row text-center mb-5">
				<div class="col-md-4">
					<div class="hero-logo mb-4 bg-primary border-0">
						<i class="fas fa-robot fa-2x text-white"></i>
					</div>
					<h4>AI整合</h4>
					<p>整合人工智慧技術，提供智慧化開發輔助和自動化測試工具。</p>
				</div>
				<div class="col-md-4">
					<div class="hero-logo mb-4 bg-success border-0">
						<i class="fas fa-cloud fa-2x text-white"></i>
					</div>
					<h4>雲端原生</h4>
					<p>深度支援雲端原生架構，提供無縫的雲端部署和擴展能力。</p>
				</div>
				<div class="col-md-4">
					<div class="hero-logo mb-4 bg-warning border-0">
						<i class="fas fa-shield-alt fa-2x text-white"></i>
					</div>
					<h4>安全性強化</h4>
					<p>提升安全性標準，整合最新的安全技術和最佳實務。</p>
				</div>

				<div class="col-md-4">
					<div class="hero-logo mb-4 bg-info border-0">
						<i class="fas fa-code-branch fa-2x text-white"></i>
					</div>
					<h4>多語言支援</h4>
					<p>擴展支援更多程式語言和框架，滿足多元開發需求。</p>
				</div>
				<div class="col-md-4">
					<div class="hero-logo mb-4 bg-danger border-0">
						<i class="fas fa-chart-line fa-2x text-white"></i>
					</div>
					<h4>效能優化</h4>
					<p>持續優化效能，提供更快的運行速度和更好的使用者體驗。</p>
				</div>
				<div class="col-md-4">
					<div class="hero-logo mb-4 bg-secondary border-0">
						<i class="fas fa-users-cog fa-2x text-white"></i>
					</div>
					<h4>企業級解決方案</h4>
					<p>提供完整的企業級應用解決方案，支援大型專案開發。</p>
				</div>
			</div>
		</div>
	</section>

	<section id="future-service-structure" class="full-height">
		<div class="container text-center">
			<h2 class="text-center my-4">期望服務結構</h2>
			
			<div class="row">
				<div class="col">
					<div class="hero-logo mb-4 bg-danger border-0">
						<i class="fas fa-gem fa-2x text-white"></i>
					</div>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-warning border-0">
						<i class="fas fa-gem fa-2x text-white"></i>
					</div>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-primary border-0">
						<i class="fas fa-gem fa-2x text-white"></i>
					</div>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-success border-0">
						<i class="fas fa-gem fa-2x text-white"></i>
					</div>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-info border-0">
						<i class="fas fa-gem fa-2x text-white"></i>
					</div>
				</div>
			</div>

			<div class="connection-lines">
				<div class="horizontal-line"></div>
			</div>

			<div class="connection-lines">
				<div class="vertical-line"></div>
				<div class="diagonal-line left"></div>
				<div class="diagonal-line right"></div>
			</div>

			<div class="row">
				<div class="col">
					<div class="hero-logo mb-4 bg-secondary border-0">
						<i class="fas fa-server fa-2x text-white"></i>
					</div>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-secondary border-0">
						<i class="fas fa-server fa-2x text-white"></i>
					</div>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-secondary border-0">
						<i class="fas fa-server fa-2x text-white"></i>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section>
		<div class="container text-center">
			<p class="mb-0">© 2025 DX Cloud Development Dept.</p>
		</div>
	</section>
</div>

</template>
