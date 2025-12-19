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
				<li class="nav-item"><a href="#what-do-we-do" class="nav-link">What do we do</a></li>
				<li class="nav-item"><a href="#estella" class="nav-link">Estella</a></li>
				<li class="nav-item"><a href="#architecture" class="nav-link">Architecture</a></li>
				<li class="nav-item"><a href="#how" class="nav-link">HOW</a></li>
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

	<!-- WHY -->
	<section id="why" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4"><span class="text-primary">WHY</span> Develop Estella?</h2>
			<!-- <p class="lead mb-4">以往開發時，我們總是遇到相同套件重複開發的問題</p>
			<p class="lead mb-4">以至於修改一個功能時，需要在多個專案中修改同一份檔案，曠日費時。</p>
			<p class="lead mb-4">Estella Framework 的出現，正是為了解決這些問題，提升開發效率和專案管理的便利性。</p> -->
		</div>
	</section>

	<section id="current" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4"><span class="text-danger">以前的開發模式</span></h2>

			<div class="mb-4">
				<div class="row justify-content-center">
					<div class="col-md-4">
						<div class="card border-info mb-3">
							<div class="card-body">
								<i class="fas fa-project-diagram fa-3x mb-3 text-primary"></i>
								<h5>部落格專案 A</h5>
								<p>包含共用套件</p>
								<p><span class="text-success">驗證、登入、資料庫連接</span> 部落格等功能</p>
							</div>
						</div>
					</div>
					<div class="col-md-4">
						<div class="card border-danger mb-3">
							<div class="card-body">
								<i class="fas fa-copy fa-3x mb-3 text-danger"></i>
								<h5>重複開發</h5>
								<p>相同套件在每個專案中重寫/複製</p>
								<p>造成管理上的困難與複雜度</p>
							</div>
						</div>
					</div>
					<div class="col-md-4">
						<div class="card border-info mb-3">
							<div class="card-body">
								<i class="fas fa-project-diagram fa-3x mb-3 text-primary"></i>
								<h5>商城專案 B</h5>
								<p>包含共用套件</p>
								<p><span class="text-success">驗證、登入、資料庫連接</span> 商城等功能</p>
							</div>
						</div>
					</div>
				</div>
			</div>

			<div class="mt-4">
				<div class="row">
					<div class="offset-2 col-8">
						<div class="alert alert-danger text-center shadow-lg">
							<i class="fas fa-exclamation-triangle fa-4x mb-3 text-danger"></i>
							<h3 class="text-danger">維護困難！</h3>
							<p class="lead text-danger">10個專案要修改10個地方！！</p>
						</div>
					</div>
				</div>
			</div>
			<!-- 
			<p class="lead mb-4">在過去的開發過程中，每當啟動新專案時，我們總是從頭開始重複開發相同的套件和元件。</p>
			<p class="lead mb-4">例如，驗證模組、資料庫連接、日誌記錄等功能，在每個專案中都被重新撰寫一遍。</p>
			<p class="lead mb-4">當需要修改一個共用功能時，例如更新驗證邏輯，我們必須在多個專案中找到並修改同一份檔案，耗費大量時間且容易出錯。</p>
			<p class="lead mb-4">這種模式不僅降低了開發效率，還增加了維護成本和風險。</p> -->

			<!-- <p class="lead mb-4">Estella Framework 提供了一個統一的平台，讓開發者可以輕鬆地使用預建模組和微服務整合。</p>
			<p class="lead mb-4">這不僅減少了重複開發的工作量，還提高了專案的可維護性和擴展性。</p>
			<p class="lead mb-4">現在，開發者可以專注於創造價值，而不是重複造輪子。</p> -->

			<!--
			
			<h2 class="mb-4">Introduction</h2>
			<p class="lead mb-4">Estella Framework 是一個基於 Ginova 的高效能應用框架，專為構建模組化和可擴展的網頁應用程式而設計。</p>
			<p class="lead mb-4">它提供了一套完整的工具和元件，幫助開發者快速構建和部署微服務應用程式。</p>
			-->
		</div>
	</section>

	<section class="full-height">
		<div class="container text-center">
			<h2 class="mb-4"><span class="text-primary">現在的開發模式</span></h2>

			<div class="mb-4">
				<div class="row">
					<div class="col-8 offset-2">

						<div class="card border-primary mb-3">
							<div class="card-body">
								<h5 class="card-title mb-4">Estella Framework + Ginova</h5>
								<div class="row justify-content-center">
									<div class="col-md-6">
										<div class="card border-0 mb-3">
											<div class="card-body">
												<i class="fas fa-project-diagram fa-3x mb-3 text-primary"></i>
												<h5>專案 A / B / C ...</h5>
												<p>使用 Estella Framework 作為基礎</p>
												<p>專注於業務邏輯開發</p>
											</div>
										</div>	
									</div>
									<div class="col-md-6">
										<div class="card border-success mb-3">
											<div class="card-body">
												<i class="fas fa-gem fa-3x mb-3 text-success"></i>
												<h5>Ginova</h5>
												<p>包含共用套件與微服務整合</p>
												<p><span class="text-success">登入、驗證、除錯、日誌記錄、檔案管理</span> 等功能</p>
											</div>
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
				</div>
			</div>
			<div class="mt-4">
				<div class="row">
					<div class="offset-2 col-8">
						<div class="alert alert-success text-center shadow-lg">
							<i class="fas fa-check-circle fa-4x mb-3 text-success"></i>
							<h3 class="text-success">維護簡單！</h3>
							<p class="lead text-success">只需修改 Ginova 即可應用於所有專案</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- WHAT -->
	<section id="what" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4"><span class="text-primary">WHAT</span> Do We Do?</h2>
			<!-- <p class="lead mb-4">Estella Framework 是一個基於 Ginova 的高效能應用框架，專為構建模組化和可擴展的網頁應用程式而設計。</p>
			<p class="lead mb-4">它提供了一套完整的工具和元件，幫助開發者快速構建和部署微服務應用程式。</p> -->
		</div>
	</section>

	<section id="what-do-we-do" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4">包心粉圓</h2>
			<p class="lead mb-4">提供統一的開發平台，每個專案裡都能包覆 Ginova 作為主要核心</p>
			<div class="row align-items-start">
				<div class="col-md-6">
					<h4 class="mb-3">專案</h4>
					<div class="d-flex flex-column">
						<div class="card border-primary mb-3">
							<div class="card-body">
								<div class="row">
									<div class="col-6 text-center">
										<i class="fas fa-project-diagram fa-2x mb-2 text-primary"></i>
										<h6>專案 A</h6>
									</div>
									<div class="col-6 text-center">
										<div class="border border-primary p-2 rounded">
											<i class="fas fa-gem fa-2x mb-2 text-primary"></i>
											<div>Ginova</div>
										</div>
									</div>
								</div>
							</div>
						</div>
						<div class="card border-primary mb-3">
							<div class="card-body">
								<div class="row">
									<div class="col-6 text-center">
										<i class="fas fa-project-diagram fa-2x mb-2 text-primary"></i>
										<h6>專案 B</h6>
									</div>
									<div class="col-6 text-center">
										<div class="border border-primary p-2 rounded">
											<i class="fas fa-gem fa-2x mb-2 text-primary"></i>
											<div>Ginova</div>
										</div>
									</div>
								</div>
							</div>
						</div>
						<div class="card border-primary mb-3">
							<div class="card-body">
								<div class="row">
									<div class="col-6 text-center">
										<i class="fas fa-project-diagram fa-2x mb-2 text-primary"></i>
										<h6>專案 C</h6>
									</div>
									<div class="col-6 text-center">
										<div class="border border-primary p-2 rounded">
											<i class="fas fa-gem fa-2x mb-2 text-primary"></i>
											<div>Ginova</div>
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
				</div>
				<div class="col-md-4 offset-md-2">
					<h4 class="mb-3">微服務</h4>
					<div class="d-flex flex-column">
						<div class="card border-success mb-3">
							<div class="card-body text-center">
								<i class="fas fa-server fa-2x mb-2 text-success"></i>
								<h6>Auth Service</h6>
							</div>
						</div>
						<div class="card border-success mb-3">
							<div class="card-body text-center">
								<i class="fas fa-envelope fa-2x mb-2 text-success"></i>
								<h6>Mail Service</h6>
							</div>
						</div>
						<div class="card border-success">
							<div class="card-body text-center">
								<i class="fas fa-file-pdf fa-2x mb-2 text-success"></i>
								<h6>PDF</h6>
							</div>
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

	<section class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">預期</h2>
				<div>預期減少 <span class="text-primary fs-1">80</span>% 的重複開發工作量</div>
				<p class="lead text-success">提升開發效率與專案維護性</p>
			</div>
		</div>
	</section>

	<section id="ginova-detail" class="full-height d-none">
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
								<div class="border py-3">
									<span class="badge text-bg-secondary">Frontend</span>
									<div>前端應用程式</div>
								</div>
							</div>
							<div class="col-12">
								<div class="row">
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-down"></i>
											</div>
											<div class="">
												<span class="badge text-bg-warning">Request</span>
												<div>接收請求</div>
											</div>
										</div>
									</div>
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-up"></i>
											</div>
											<div class="">
												<span class="badge text-bg-warning">Response</span>
												<div>回應請求</div>
											</div>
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
											<div class="">
												<span class="badge text-bg-warning">Router</span>
												<div>路由處理，導向正確的控制器</div>
											</div>
										</div>
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-down"></i>
											</div>
											<div class="">
												<span class="badge text-bg-warning">Middleware</span>
												<div>中間件，處理權限、日誌等</div>
											</div>
										</div>
									</div>
									<div class="col-6">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-up"></i>
											</div>
											<div class="">
												<span class="badge text-bg-primary">Serializer</span>
												<div>格式化回應資料</div>
											</div>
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
								<div class="border py-3">
									<span class="badge text-bg-primary">Controller</span>
									<div>處理業務邏輯</div>
								</div>
							</div>
							<div class="col-12">
								<div class="border border-top-0 py-3 position-relative">
									<div class="arrow-top">
										<i class="fa-solid fa-sort fa-xs"></i>
									</div>
									<div class="">
										<span class="badge text-bg-primary">Repository</span>
										<div>處理資料存取</div>
									</div>
								</div>
							</div>
							<div class="col-12">
								<div class="row">
									<div class="col-8">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-sort fa-xs"></i>
											</div>
											<div class="">
												<span class="badge text-bg-primary">Model</span>
												<div>資料模型，定義資料結構</div>
											</div>
										</div>
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-sort fa-xs"></i>
											</div>
											<div class="">
												<span class="badge text-bg-secondary">Database</span>
												<div>資料庫，儲存資料</div>
											</div>
										</div>
									</div>

									<div class="col-4">
										<div class="border border-top-0 py-3 position-relative">
											<div class="arrow-top">
												<i class="fa-solid fa-angle-up"></i>
											</div>
											<div class="">
												<span class="badge text-bg-success">Console/Scheduler</span>
												<div>後台任務與排程<br>可進入主機後，使用終端機操作</div>
											</div>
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



	<section class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">檔案結構</h2>
				<div class="tree-container">
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> core-framework-proposal.md
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> install.sh
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> proposal.md
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> README.md
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder-open text-primary"></i> estella/
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> console.sh
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> go.mod
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> main.go
							</div>
							<details class="tree-item ml-3">
								<summary class="tree-summary">
									<i class="fas fa-folder text-warning"></i> config/
								</summary>
								<div class="tree-children">
									<div class="tree-item ml-4">
										<i class="fas fa-file text-secondary"></i> app.yaml
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-file text-secondary"></i> app.yaml.example
									</div>
								</div>
							</details>
							<details class="tree-item ml-3">
								<summary class="tree-summary">
									<i class="fas fa-folder text-warning"></i> database/
								</summary>
								<div class="tree-children">
									<div class="tree-item ml-4">
										<i class="fas fa-file text-secondary"></i> connect.go
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-file text-secondary"></i> seed.go
									</div>
								</div>
							</details>
							<details class="tree-item ml-3">
								<summary class="tree-summary">
									<i class="fas fa-folder text-warning"></i> internal/
								</summary>
								<div class="tree-children">
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> app/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> config/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> middleware/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> model/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> params/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> repository/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> resource/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> router/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> serializer/
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-folder text-warning"></i> utility/
									</div>
								</div>
							</details>
							<!-- 更多子項目 -->
						</div>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder-open text-primary"></i> estella-introduction/
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> index.html
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> package.json
							</div>
							<details class="tree-item ml-3">
								<summary class="tree-summary">
									<i class="fas fa-folder text-warning"></i> src/
								</summary>
								<div class="tree-children">
									<div class="tree-item ml-4">
										<i class="fas fa-file text-secondary"></i> App.vue
									</div>
									<div class="tree-item ml-4">
										<i class="fas fa-file text-secondary"></i> main.ts
									</div>
								</div>
							</details>
						</div>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder-open text-primary"></i> ginova/
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> config.go
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> http.go
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-folder text-warning"></i> database/
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-folder text-warning"></i> model/
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-folder text-warning"></i> service/
							</div>
							<!-- 更多 -->
						</div>
					</details>
				</div>
			</div>
		</div>
	</section>

	<section class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">預期</h2>
				<div>預期加快 <span class="text-primary fs-1">50</span>% 的開發速度</div>
				<p class="lead text-success">因為將框架與元件都模組化，減少重複開發工作，<br>並且統一開發標準和流程。</p>
			</div>
		</div>
	</section>

	<section class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">目標</h2>
				<div>目標提升 <span class="text-primary fs-1">60</span>% 的專案交付速度</div>
				<p class="lead text-success">透過標準化的開發流程與模組化架構，<br>加快專案開發與交付的速度。</p>
			</div>
		</div>
	</section>

	<section id="how" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4"><span class="text-primary">HOW</span> to develop new features?</h2>
			<p class="lead mb-4">使用 Estella Framework 開發新功能只需簡單幾步，專注於業務邏輯而非重複開發。</p>
			<div class="row justify-content-center align-items-center">
				<div class="col-md-3">
					<div class="card border-primary mb-3">
						<div class="card-body">
							<i class="fas fa-rocket fa-3x mb-3 text-primary"></i>
							<h5>1. 初始化專案</h5>
							<p>使用 Estella Framework 模板快速啟動新專案。</p>
						</div>
					</div>
				</div>
				<div class="col-auto">
					<i class="fas fa-arrow-right fa-2x text-secondary"></i>
				</div>
				<div class="col-md-3">
					<div class="card border-success mb-3">
						<div class="card-body">
							<i class="fas fa-gem fa-3x mb-3 text-success"></i>
							<h5>2. 使用 Ginova 模組</h5>
							<p>整合驗證、日誌、儲存等預建元件。</p>
						</div>
					</div>
				</div>
				<div class="col-auto">
					<i class="fas fa-arrow-right fa-2x text-secondary"></i>
				</div>
				<div class="col-md-3">
					<div class="card border-info mb-3">
						<div class="card-body">
							<i class="fas fa-server fa-3x mb-3 text-info"></i>
							<h5>3. 整合微服務</h5>
							<p>輕鬆連接 Auth、Mail、PDF 等外部服務。</p>
						</div>
					</div>
				</div>
			</div>
			<div class="row justify-content-center align-items-center mt-3">
				<div class="col-md-4">
					<div class="card border-warning">
						<div class="card-body">
							<i class="fas fa-code fa-3x mb-3 text-warning"></i>
							<h5>4. 開發業務邏輯</h5>
							<p>確認系統邏輯、製作資料表後，複製 Controller 等檔案，更改參數命名。</p>
						</div>
					</div>
				</div>
				<div class="col-auto">
					<i class="fas fa-arrow-right fa-2x text-secondary"></i>
				</div>
				<div class="col-md-4">
					<div class="card border-secondary">
						<div class="card-body">
							<i class="fas fa-check-circle fa-3x mb-3 text-secondary"></i>
							<h5>5. 測試與部署</h5>
							<p>使用統一標準進行測試，並部署到生產環境。</p>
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
							<p>透過預建模組和微服務整合，減少重複開發，專案開發時程可縮短40-60%。</p>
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

<style scoped>
.tree-container {
  text-align: left;
  max-width: 800px;
  margin: 0 auto;
}

.tree-item {
  margin: 5px 0;
}

.tree-summary {
  cursor: pointer;
  padding: 5px;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.tree-summary:hover {
  background-color: #f8f9fa;
}

.tree-children {
  margin-left: 20px;
}

.ml-3 { margin-left: 1rem; }
.ml-4 { margin-left: 1.5rem; }
</style>
