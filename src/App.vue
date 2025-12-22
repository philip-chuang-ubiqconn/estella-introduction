<template>
<div class="main">
	<section class="bg-white" style="position: fixed; top: 0; width: 100%; z-index: 10; background: white; border-bottom: 1px solid #e9ecef;">
		<div class="container">
			<header class="d-flex justify-content-center align-items-center">
				<div class="d-flex justify-content-center pe-3">
					<ul class="nav nav-pills">
						<li class="nav-item"><a href="#why" class="nav-link">WHY</a></li>
						<li class="nav-item"><a href="#what" class="nav-link">WHAT</a></li>
						<li class="nav-item"><a href="#ginova" class="nav-link">Ginova</a></li>
					</ul>
				</div>
				<div>
					<a href="#home" class="d-flex justify-content-center align-items-center rounded-circle bg-primary text-white" style="width: 50px; height: 50px; text-decoration: none;">
						<i class="fas fa-gem"></i>
					</a>
				</div>
				<div class="d-flex justify-content-center ps-3">
					<ul class="nav nav-pills">
						<li class="nav-item"><a href="#estella" class="nav-link">Estella</a></li>
						<li class="nav-item"><a href="#how" class="nav-link">HOW</a></li>
						<li class="nav-item"><a href="#future" class="nav-link">FUTURE</a></li>
					</ul>
				</div>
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
							<p class="lead text-danger">10個專案要修改10次！！</p>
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
												<p>專注於核心邏輯開發，包含以下功能：</p>
												<p><span class="text-success">登入、驗證、除錯、日誌記錄、檔案管理</span> 等...</p>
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
			<h2 class="mb-4"><span class="text-primary">WHAT</span> Do We Want?</h2>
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
										<div class="border border-success p-2 rounded">
											<i class="fas fa-gem fa-2x mb-2 text-success"></i>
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
										<div class="border border-success p-2 rounded">
											<i class="fas fa-gem fa-2x mb-2 text-success"></i>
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
										<div class="border border-success p-2 rounded">
											<i class="fas fa-gem fa-2x mb-2 text-success"></i>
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
						<div class="card border-secondary mb-3">
							<div class="card-body text-center">
								<i class="fas fa-server fa-2x mb-2 text-secondary"></i>
								<h6>Auth Service</h6>
								<div>登入、驗證</div>
							</div>
						</div>
						<div class="card border-secondary mb-3">
							<div class="card-body text-center">
								<i class="fas fa-envelope fa-2x mb-2 text-secondary"></i>
								<h6>Mail Service</h6>
								<div>郵件服務</div>
							</div>
						</div>
						<div class="card border-secondary">
							<div class="card-body text-center">
								<i class="fas fa-file-pdf fa-2x mb-2 text-secondary"></i>
								<h6>PDF</h6>
								<div>PDF 服務</div>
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
						<p>核心組件</p>
						<p>提供專案的共用元件與微服務連接的套件</p>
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
			<div class="row text-center">
				<div class="col-auto mx-auto">
						<ul class="ginova-components">
							<li>Validation</li>
							<li>Response</li>
							<li>Logger</li>
							<li>Storage</li>
							<li>Stringx</li>
							<li>Hash</li>
							<li>HMAC</li>
							<li>GinCtx</li>
							<li>HttpClient</li>
							<li>Localization</li>
							<li>Migration</li>
							<li>...</li>
						</ul>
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
			<p class="text-center">結構流程示意</p>

			<div class="row justify-content-center">
				<div class="col-xl-8 col-12">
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
							<i class="fas fa-folder text-warning"></i> config/
							<span class="text-muted small"> - 放置設定檔</span>
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> app.yaml
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> app.yaml.example
							</div>
						</div>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> 
							console/
							<span class="badge text-bg-success">Console/Scheduler</span>
							<span class="text-muted small"> - 任務與排程</span>
						</summary>
						<div class="tree-children">
							<details class="tree-item ml-3">
								<summary class="tree-summary">
									<i class="fas fa-folder text-warning"></i> command/
								</summary>
								<div class="tree-children">
									<div class="tree-item ml-3">
										<i class="fas fa-folder text-warning"></i> ginova/
									</div>
									<div class="tree-item ml-3">
										<i class="fas fa-folder text-warning"></i> migrate/
									</div>
									<div class="tree-item ml-3">
										<i class="fas fa-folder text-warning"></i> seed/
									</div>
									<div class="tree-item ml-3">
										<i class="fas fa-folder text-warning"></i> sync/
									</div>
									<div class="tree-item ml-3">
										<i class="fas fa-file text-secondary"></i> console.go
									</div>
								</div>

							</details>
						</div>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> database/
							<span class="text-muted small"> - 資料庫設定</span>
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> connect.go
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-file text-secondary"></i> seed.go
							</div>
						</div>
					</details>
					<details class="tree-item" open>
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> internal/
							<span class="text-muted small"> - 主程式</span>
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> 
								app/ 
								<span class="badge text-bg-primary">Controller</span>
								<span class="text-muted small"> - 應用程式 業務邏輯</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> config/
							<span class="text-muted small"> - 讀取設定檔</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> 
								middleware/
								<span class="badge text-bg-warning">Middleware</span>
								<span class="text-muted small"> - 中間件</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> 
								model/
								<span class="badge text-bg-primary">Model</span>
								<span class="text-muted small"> - 資料模型，定義資料結構</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> params/
								<span class="text-muted small"> - 參數結構體，放置程式之間傳遞的資料</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> 
								repository/
								<span class="badge text-bg-primary">Repository</span>
								<span class="text-muted small"> - 資料存取</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> 
								resource/ 
								<span class="text-muted small"> - 放置模板或資源檔案</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> router/
								<span class="badge text-bg-warning">Router</span>
								<span class="text-muted small"> - 路由</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> serializer/
								<span class="badge text-bg-primary">Serializer</span>
								<span class="text-muted small"> - 格式化</span>
							</div>
							<div class="tree-item ml-3 mb-3">
								<i class="fas fa-folder text-warning"></i> utility/
								<span class="text-muted small"> - 工具函式</span>
							</div>
						</div>
					</details>
					<!-- 更多子項目 -->
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> lang/
							<span class="text-muted small"> - 語系</span>
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> scripts/
							<span class="text-muted small"> - 腳本</span>
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> storage/
							<span class="text-muted small"> - 靜態檔案，包含上傳的資料與日誌</span>
						</summary>
						<div class="tree-children">
							<div class="tree-item ml-3">
								<i class="fas fa-folder text-warning"></i> app/
							</div>
							<div class="tree-item ml-3">
								<i class="fas fa-folder text-warning"></i> log/
							</div>
						</div>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> test/
							<span class="text-muted small"> - 測試程式碼</span>
						</summary>
					</details>
					<details class="tree-item">
						<summary class="tree-summary">
							<i class="fas fa-folder text-warning"></i> tmp/
							<span class="text-muted small"> - 臨時檔案</span>
						</summary>
					</details>

					<div class="tree-item">
						<i class="fas fa-file text-secondary"></i> go.mod
					</div>
					<div class="tree-item">
						<i class="fas fa-file text-secondary"></i> main.go
							<span class="text-muted small"> - 主程式進入點</span>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">預期</h2>
				<div>整體加快 <span class="text-primary fs-1">40~60</span>% 開發速度</div>
				<p class="lead text-success">因為將框架與元件都模組化，減少重複開發工作，<br>並且統一開發標準和流程。</p>
			</div>
		</div>
	</section>

	<section class="full-height">
		<div class="container">
			<div class="text-center mb-4">
				<h2 class="mb-4">目標</h2>
				<div>目標提升 <span class="text-primary fs-1">60</span>%以上 的專案交付速度</div>
				<p class="lead text-success">透過標準化的開發流程與模組化架構，<br>加快專案開發與交付的速度。</p>
			</div>
		</div>
	</section>

	<section id="how" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4"><span class="text-primary">HOW</span> to develop new features?</h2>
		</div>
	</section>

	<section id="how2" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4">開發流程</h2>
			<p class="lead mb-4">使用 Estella Framework 開發新功能只需專注於業務邏輯而非重複開發。</p>
			<div class="row justify-content-center align-items-center">
				<div class="col-md-4">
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
				<div class="col-md-4">
					<div class="card border-success mb-3">
						<div class="card-body">
							<i class="fas fa-gem fa-3x mb-3 text-success"></i>
							<h5>2. 引入 Ginova 模組</h5>
							<p>整合驗證、日誌、儲存等預建元件，並輕鬆連接 Auth、Mail、PDF 等外部服務。</p>
						</div>
					</div>
				</div>
				<div class="col-auto">
					<i class="fas fa-arrow-right fa-2x text-secondary"></i>
				</div>
			</div>
			<div class="row justify-content-center align-items-center mt-3">
				<div class="col-md-4">
					<div class="card border-warning">
						<div class="card-body">
							<i class="fas fa-code fa-3x mb-3 text-warning"></i>
							<h5>3. 開發業務邏輯</h5>
							<p>確認系統邏輯、製作資料表後，複製 Controller 等檔案，更改參數命名。</p>
						</div>
					</div>
				</div>
				<div class="col-auto">
					<i class="fas fa-arrow-right-arrow-left fa-2x text-secondary"></i>
				</div>
				<div class="col-md-4">
					<div class="card border-secondary">
						<div class="card-body">
							<i class="fas fa-check-circle fa-3x mb-3 text-secondary"></i>
							<h5>4. 測試與部署</h5>
							<p>使用統一標準進行測試，並部署到生產環境。</p>
						</div>
					</div>
				</div>
				<div class="col-auto">
					<i class="fas fa-arrow-right fa-2x text-secondary text-white"></i>
				</div>
			</div>
		</div>
	</section>

	<section id="efficiency" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4">主要優點</h2>
			<p class="lead">使用Estella Framework後，預期開發效率可加快40-60%，大幅加快專案開發時程。</p>
			<div class="row mt-4">
				<div class="col-md-4">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-clock fa-3x mb-3 text-primary"></i>
							<h4>縮短開發時間</h4>
							<p>透過預建模組和微服務整合，減少重複開發。</p>
						</div>
					</div>
				</div>
				<div class="col-md-4">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-cogs fa-3x mb-3 text-primary"></i>
							<h4>模組化架構</h4>
							<p>採用模組化設計，易於維護和擴展。</p>
						</div>
					</div>
				</div>
				<div class="col-md-4">
					<div class="card border-0">
						<div class="card-body">
							<i class="fas fa-users fa-3x mb-3 text-primary"></i>
							<h4>團隊協作</h4>
							<p>統一的框架標準和元件<br>減少團隊溝通成本，加速專案進度。</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="future" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4">In the <span class="text-primary">Future</span></h2>
		</div>
	</section>

	<section id="future2" class="full-height">
		<div class="container text-center">
			<h2 class="text-center my-4">未來期望</h2>
			<p class="text-center lead mb-5">持續創新，整合更多先進技術，提供更強大的開發工具和生態系。</p>
			<div class="row text-center mb-5">
				<div class="col-md-3">
					<div class="hero-logo mb-4 bg-primary border-0">
						<i class="fas fa-robot fa-2x text-white"></i>
					</div>
					<h4>AI整合</h4>
					<p>整合人工智慧技術，提供智慧化開發輔助和自動化測試工具。</p>
				</div>
				<div class="col-md-3">
					<div class="hero-logo mb-4 bg-warning border-0">
						<i class="fas fa-shield-alt fa-2x text-white"></i>
					</div>
					<h4>安全性強化</h4>
					<p>提升安全性標準，整合最新的安全技術和最佳實務。</p>
				</div>
				<div class="col-md-3">
					<div class="hero-logo mb-4 bg-danger border-0">
						<i class="fas fa-chart-line fa-2x text-white"></i>
					</div>
					<h4>效能優化</h4>
					<p>持續優化效能，提供更快的運行速度和更好的使用者體驗。</p>
				</div>
				<div class="col-md-3">
					<div class="hero-logo mb-4 bg-success border-0">
						<i class="fas fa-sync fa-2x text-white"></i>
					</div>
					<h4>持續開發</h4>
					<p>不斷推進功能更新和技術創新，保持框架的競爭力和先進性。</p>
				</div>
			</div>
		</div>
	</section>

	<section id="future-service-structure" class="full-height">
		<div class="container text-center">
			<h2 class="text-center my-4">服務結構</h2>
			
			<div class="row">
				<div class="col">
					<div class="hero-logo mb-4 border border-danger border-3">
						<i class="fas fa-gem fa-2x text-dark"></i>
					</div>
					<span class="text-secondary small">Worklog</span>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 border border-warning border-3">
						<i class="fas fa-gem fa-2x text-dark"></i>
					</div>
					<span class="text-secondary small">GSS</span>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 border border-primary border-3">
						<i class="fas fa-gem fa-2x text-dark"></i>
					</div>
					<span class="text-secondary small">PMS</span>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 border border-success border-3">
						<i class="fas fa-gem fa-2x text-dark"></i>
					</div>
					<span class="text-secondary small">REC</span>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 border border-info border-3">
						<i class="fas fa-gem fa-2x text-dark"></i>
					</div>
					<span class="text-secondary small">...</span>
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
					<span class="text-secondary small">Auth</span>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-secondary border-0">
						<i class="fas fa-server fa-2x text-white"></i>
					</div>
					<span class="text-secondary small">Mail</span>
				</div>
				<div class="col">
					<div class="hero-logo mb-4 bg-secondary border-0">
						<i class="fas fa-server fa-2x text-white"></i>
					</div>
					<span class="text-secondary small">PDF</span>
				</div>
			</div>
		</div>
	</section>


	<section id="thanks" class="full-height">
		<div class="container text-center">
			<h2 class="mb-4">Thank You!</h2>
			<div class="hero-logo hero-logo-lg hero-logo-rainbow mb-4">
				<i class="fas fa-gem fa-5x text-primary"></i>
			</div>
			<div>
				<p class="lead">歡迎提出寶貴的意見和建議。</p>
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
