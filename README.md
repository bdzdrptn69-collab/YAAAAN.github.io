# YAAAAN.github.io[index.html](https://github.com/user-attachments/files/23620096/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>乡村综合服务平台</title>
    <!-- 引入Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入Font Awesome图标 -->
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <!-- 引入Chart.js用于数据可视化 -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.8/dist/chart.umd.min.js"></script>
    
    <!-- 配置Tailwind自定义主题 -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#2E7D32', // 主色调：绿色（代表乡村、环保）
                        secondary: '#1976D2', // 辅助色：蓝色（代表科技、水）
                        accent: '#FF8F00', // 强调色：橙色
                        neutral: '#F5F5F5', // 中性色：浅灰
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    
    <!-- 自定义工具类 -->
    <style type="text/tailwindcss">
        @layer utilities {
            .content-auto {
                content-visibility: auto;
            }
            .card-shadow {
                box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            }
            .transition-custom {
                transition: all 0.3s ease;
            }
        }
    </style>
    
    <style>
        /* 基础动画定义 */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .animate-fadeIn {
            animation: fadeIn 0.5s ease forwards;
        }
        
        /* 平滑滚动 */
        html {
            scroll-behavior: smooth;
        }
        
        /* 加载动画 */
        .loader {
            border-top-color: #2E7D32;
            animation: spinner 0.6s linear infinite;
        }
        
        @keyframes spinner {
            to { transform: rotate(360deg); }
        }
    </style>
</head>

<body class="bg-gray-50 font-sans text-gray-800">
    <!-- 导航栏 -->
    <header id="navbar" class="fixed w-full bg-white/95 shadow-md z-50 transition-all duration-300">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fa fa-home text-primary text-2xl"></i>
                <h1 class="text-xl font-bold text-primary">乡村综合服务平台</h1>
            </div>
            
            <!-- 桌面端导航 -->
            <nav class="hidden md:flex space-x-6">
                <a href="#home" class="nav-link hover:text-primary transition-custom">首页</a>
                <a href="#environment" class="nav-link hover:text-primary transition-custom">环境检测</a>
                <a href="#energy" class="nav-link hover:text-primary transition-custom">能耗管理</a>
                <a href="#construction" class="nav-link hover:text-primary transition-custom">施工管理</a>
                <a href="#housing" class="nav-link hover:text-primary transition-custom">建房指导</a>
                <a href="#ai" class="nav-link hover:text-primary transition-custom">AI咨询</a>
            </nav>
            
            <!-- 移动端菜单按钮 -->
            <button id="menuBtn" class="md:hidden text-gray-700 focus:outline-none">
                <i class="fa fa-bars text-xl"></i>
            </button>
        </div>
        
        <!-- 移动端导航菜单 -->
        <div id="mobileMenu" class="md:hidden hidden bg-white border-t animate-fadeIn">
            <div class="container mx-auto px-4 py-2 flex flex-col space-y-3">
                <a href="#home" class="py-2 hover:text-primary transition-custom">首页</a>
                <a href="#environment" class="py-2 hover:text-primary transition-custom">环境检测</a>
                <a href="#energy" class="py-2 hover:text-primary transition-custom">能耗管理</a>
                <a href="#construction" class="py-2 hover:text-primary transition-custom">施工管理</a>
                <a href="#housing" class="py-2 hover:text-primary transition-custom">建房指导</a>
                <a href="#ai" class="py-2 hover:text-primary transition-custom">AI咨询</a>
            </div>
        </div>
    </header>

    <!-- 主页英雄区 -->
    <section id="home" class="pt-24 pb-16 md:pt-32 md:pb-24 bg-gradient-to-b from-primary/10 to-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-[clamp(1.8rem,5vw,3rem)] font-bold text-gray-800 mb-4">
                    乡村综合服务一体化平台
                </h2>
                <p class="text-gray-600 max-w-2xl mx-auto text-lg">
                    提供环境监测、能耗管理、施工记录、建房指导和AI咨询等全方位服务
                </p>
            </div>
            
            <!-- 功能入口卡片 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- 环境检测卡片 -->
                <a href="#environment" class="bg-white rounded-xl p-6 card-shadow hover:shadow-lg hover:-translate-y-1 transition-custom border-t-4 border-primary group">
                    <div class="w-14 h-14 bg-primary/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-primary/20 transition-custom">
                        <i class="fa fa-thermometer-half text-primary text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">环境检测</h3>
                    <p class="text-gray-600">实时监测温湿度数据，掌握环境变化趋势</p>
                    <div class="mt-4 text-primary flex items-center">
                        <span>查看详情</span>
                        <i class="fa fa-arrow-right ml-2 group-hover:ml-3 transition-custom"></i>
                    </div>
                </a>
                
                <!-- 能耗管理卡片 -->
                <a href="#energy" class="bg-white rounded-xl p-6 card-shadow hover:shadow-lg hover:-translate-y-1 transition-custom border-t-4 border-secondary group">
                    <div class="w-14 h-14 bg-secondary/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-secondary/20 transition-custom">
                        <i class="fa fa-bolt text-secondary text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">能耗管理</h3>
                    <p class="text-gray-600">记录用电用水数据，分析能耗情况</p>
                    <div class="mt-4 text-secondary flex items-center">
                        <span>查看详情</span>
                        <i class="fa fa-arrow-right ml-2 group-hover:ml-3 transition-custom"></i>
                    </div>
                </a>
                
                <!-- 施工管理卡片 -->
                <a href="#construction" class="bg-white rounded-xl p-6 card-shadow hover:shadow-lg hover:-translate-y-1 transition-custom border-t-4 border-accent group">
                    <div class="w-14 h-14 bg-accent/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-accent/20 transition-custom">
                        <i class="fa fa-camera text-accent text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">施工管理</h3>
                    <p class="text-gray-600">上传施工照片，提交日报周报</p>
                    <div class="mt-4 text-accent flex items-center">
                        <span>查看详情</span>
                        <i class="fa fa-arrow-right ml-2 group-hover:ml-3 transition-custom"></i>
                    </div>
                </a>
                
                <!-- 建房指导卡片 -->
                <a href="#housing" class="bg-white rounded-xl p-6 card-shadow hover:shadow-lg hover:-translate-y-1 transition-custom border-t-4 border-purple-600 group">
                    <div class="w-14 h-14 bg-purple-600/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-purple-600/20 transition-custom">
                        <i class="fa fa-building text-purple-600 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">建房指导</h3>
                    <p class="text-gray-600">提供自建房科普知识和指导建议</p>
                    <div class="mt-4 text-purple-600 flex items-center">
                        <span>查看详情</span>
                        <i class="fa fa-arrow-right ml-2 group-hover:ml-3 transition-custom"></i>
                    </div>
                </a>
                
                <!-- AI咨询卡片 -->
                <a href="#ai" class="bg-white rounded-xl p-6 card-shadow hover:shadow-lg hover:-translate-y-1 transition-custom border-t-4 border-teal-500 group">
                    <div class="w-14 h-14 bg-teal-500/10 rounded-full flex items-center justify-center mb-4 group-hover:bg-teal-500/20 transition-custom">
                        <i class="fa fa-comments text-teal-500 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">AI咨询</h3>
                    <p class="text-gray-600">智能问答系统，解答各类疑问</p>
                    <div class="mt-4 text-teal-500 flex items-center">
                        <span>查看详情</span>
                        <i class="fa fa-arrow-right ml-2 group-hover:ml-3 transition-custom"></i>
                    </div>
                </a>
            </div>
        </div>
    </section>

    <!-- 1. 环境检测模块 -->
    <section id="environment" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-gray-800 mb-3">环境检测</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">实时监测温湿度数据，掌握环境变化趋势，为农业生产和日常生活提供参考</p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <!-- 实时数据卡片 -->
                <div class="bg-white rounded-xl p-6 card-shadow">
                    <h3 class="text-xl font-semibold mb-4 flex items-center">
                        <i class="fa fa-dashboard text-primary mr-2"></i>实时温湿度数据
                    </h3>
                    
                    <div class="grid grid-cols-2 gap-6 mb-6">
                        <!-- 温度卡片 -->
                        <div class="bg-gray-50 rounded-lg p-5 text-center border border-gray-100">
                            <div class="text-4xl font-bold text-red-500 mb-2" id="temperature">26°C</div>
                            <div class="text-gray-500">当前温度</div>
                        </div>
                        
                        <!-- 湿度卡片 -->
                        <div class="bg-gray-50 rounded-lg p-5 text-center border border-gray-100">
                            <div class="text-4xl font-bold text-blue-500 mb-2" id="humidity">65%</div>
                            <div class="text-gray-500">当前湿度</div>
                        </div>
                    </div>
                    
                    <div class="flex justify-between items-center mb-4">
                        <div>
                            <span class="text-sm text-gray-500">最后更新时间：</span>
                            <span class="text-sm font-medium" id="updateTime">2023-06-15 14:30:22</span>
                        </div>
                        <button id="refreshEnvData" class="text-primary text-sm flex items-center hover:underline">
                            <i class="fa fa-refresh mr-1"></i> 刷新数据
                        </button>
                    </div>
                    
                    <div class="bg-gray-50 p-4 rounded-lg">
                        <h4 class="font-medium mb-2">环境状态评估</h4>
                        <p class="text-gray-600 text-sm" id="envAssessment">当前环境温度适宜，湿度适中，适合农作物生长和户外活动。</p>
                    </div>
                </div>
                
                <!-- 历史数据图表 -->
                <div class="bg-white rounded-xl p-6 card-shadow">
                    <h3 class="text-xl font-semibold mb-4 flex items-center">
                        <i class="fa fa-line-chart text-primary mr-2"></i>温湿度趋势图
                    </h3>
                    
                    <div class="mb-4 flex flex-wrap gap-2">
                        <button class="time-filter-btn bg-primary text-white px-3 py-1 rounded-full text-sm active" data-period="day">今日</button>
                        <button class="time-filter-btn bg-gray-200 text-gray-700 px-3 py-1 rounded-full text-sm" data-period="week">本周</button>
                        <button class="time-filter-btn bg-gray-200 text-gray-700 px-3 py-1 rounded-full text-sm" data-period="month">本月</button>
                    </div>
                    
                    <div class="h-64">
                        <canvas id="envChart"></canvas>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 2. 能耗管理模块 -->
    <section id="energy" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-gray-800 mb-3">能耗管理</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">记录和分析用电用水数据，帮助村民合理规划资源使用，节约能源</p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- 用电数据 -->
                <div class="bg-white rounded-xl p-6 card-shadow lg:col-span-1">
                    <h3 class="text-xl font-semibold mb-4 flex items-center">
                        <i class="fa fa-bolt text-yellow-500 mr-2"></i>用电情况
                    </h3>
                    
                    <div class="text-center mb-6">
                        <div class="text-4xl font-bold text-yellow-500 mb-1" id="electricityUsage">128</div>
                        <div class="text-gray-500">本月用电量 (kWh)</div>
                    </div>
                    
                    <div class="space-y-4">
                        <div>
                            <div class="flex justify-between text-sm mb-1">
                                <span>与上月相比</span>
                                <span class="text-green-500 flex items-center"><i class="fa fa-arrow-down mr-1"></i> 8%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-yellow-500 h-2 rounded-full" style="width: 75%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between text-sm mb-1">
                                <span>平均每日</span>
                                <span>4.27 kWh</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-yellow-400 h-2 rounded-full" style="width: 45%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between text-sm mb-1">
                                <span>最高单日</span>
                                <span>6.8 kWh</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-yellow-600 h-2 rounded-full" style="width: 65%"></div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- 用水数据 -->
                <div class="bg-white rounded-xl p-6 card-shadow lg:col-span-1">
                    <h3 class="text-xl font-semibold mb-4 flex items-center">
                        <i class="fa fa-tint text-blue-500 mr-2"></i>用水情况
                    </h3>
                    
                    <div class="text-center mb-6">
                        <div class="text-4xl font-bold text-blue-500 mb-1" id="waterUsage">32</div>
                        <div class="text-gray-500">本月用水量 (m³)</div>
                    </div>
                    
                    <div class="space-y-4">
                        <div>
                            <div class="flex justify-between text-sm mb-1">
                                <span>与上月相比</span>
                                <span class="text-red-500 flex items-center"><i class="fa fa-arrow-up mr-1"></i> 5%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-blue-500 h-2 rounded-full" style="width: 60%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between text-sm mb-1">
                                <span>平均每日</span>
                                <span>1.07 m³</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-blue-400 h-2 rounded-full" style="width: 35%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between text-sm mb-1">
                                <span>最高单日</span>
                                <span>1.8 m³</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-2">
                                <div class="bg-blue-600 h-2 rounded-full" style="width: 55%"></div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- 能耗分析 -->
                <div class="bg-white rounded-xl p-6 card-shadow lg:col-span-1">
                    <h3 class="text-xl font-semibold mb-4 flex items-center">
                        <i class="fa fa-pie-chart text-secondary mr-2"></i>能耗分析
                    </h3>
                    
                    <div class="h-48 mb-4">
                        <canvas id="energyPieChart"></canvas>
                    </div>
                    
                    <div class="space-y-3">
                        <div class="flex items-center">
                            <div class="w-3 h-3 rounded-full bg-yellow-500 mr-2"></div>
                            <span class="text-sm">电力消耗: 76%</span>
                        </div>
                        <div class="flex items-center">
                            <div class="w-3 h-3 rounded-full bg-blue-500 mr-2"></div>
                            <span class="text-sm">水资源消耗: 24%</span>
                        </div>
                    </div>
                    
                    <div class="mt-6 p-3 bg-blue-50 rounded-lg border border-blue-100">
                        <h4 class="font-medium text-sm mb-1">节能建议</h4>
                        <p class="text-gray-600 text-sm">近期用水量有所上升，建议检查是否有漏水情况，合理安排灌溉时间可有效节约水资源。</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. 施工管理模块 -->
    <section id="construction" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-gray-800 mb-3">施工管理</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">上传施工照片，记录施工进度，提交日报周报，方便工程管理和监督</p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- 照片上传区域 -->
                <div class="bg-white rounded-xl p-6 card-shadow lg:col-span-1">
                    <h3 class="text-xl font-semibold mb-4 flex items-center">
                        <i class="fa fa-upload text-accent mr-2"></i>上传施工照片
                    </h3>
                    
                    <div id="dropArea" class="border-2 border-dashed border-gray-300 rounded-lg p-6 text-center mb-4 hover:border-accent transition-custom cursor-pointer">
                        <i class="fa fa-camera text-4xl text-gray-400 mb-2"></i>
                        <p class="text-gray-500">点击或拖拽照片到此处上传</p>
                        <p class="text-xs text-gray-400 mt-1">支持JPG、PNG格式，最大5MB</p>
                        <input type="file" id="photoUpload" accept="image/*" class="hidden" multiple>
                    </div>
                    
                    <div class="mb-4">
                        <label class="block text-sm font-medium text-gray-700 mb-1">施工阶段</label>
                        <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-accent focus:border-transparent">
                            <option>地基施工</option>
                            <option>主体结构</option>
                            <option>墙体砌筑</option>
                            <option>屋顶施工</option>
                            <option>室内装修</option>
                            <option>水电安装</option>
                        </select>
                    </div>
                    
                    <div class="mb-4">
                        <label class="block text-sm font-medium text-gray-700 mb-1">备注说明</label>
                        <textarea class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-accent focus:border-transparent" rows="3" placeholder="请输入施工情况说明..."></textarea>
                    </div>
                    
                    <button class="w-full bg-accent text-white py-2 px-4 rounded-md hover:bg-accent/90 transition-custom flex items-center justify-center">
                        <i class="fa fa-save mr-2"></i> 保存并上传
                    </button>
                </div>
                
                <!-- 已上传照片和报表 -->
                <div class="bg-white rounded-xl p-6 card-shadow lg:col-span-2">
                    <div class="flex flex-wrap justify-between items-center mb-6">
                        <h3 class="text-xl font-semibold flex items-center">
                            <i class="fa fa-history text-accent mr-2"></i>施工记录
                        </h3>
                        
                        <div class="flex space-x-2 mt-2 sm:mt-0">
                            <button class="report-tab-btn bg-accent text-white px-3 py-1 rounded-md text-sm active" data-type="photos">照片记录</button>
                            <button class="report-tab-btn bg-gray-200 text-gray-700 px-3 py-1 rounded-md text-sm" data-type="reports">日报周报</button>
                        </div>
                    </div>
                    
                    <!-- 照片记录区域 -->
                    <div id="photosSection">
                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-4">
                            <!-- 示例照片1 -->
                            <div class="relative group">
                                <img src="https://picsum.photos/seed/construction1/300/200" alt="施工照片" class="w-full h-40 object-cover rounded-lg">
                                <div class="absolute inset-0 bg-black/50 rounded-lg opacity-0 group-hover:opacity-100 transition-custom flex items-center justify-center">
                                    <button class="text-white bg-white/20 p-2 rounded-full mx-1 hover:bg-white/30">
                                        <i class="fa fa-eye"></i>
                                    </button>
                                    <button class="text-white bg-white/20 p-2 rounded-full mx-1 hover:bg-white/30">
                                        <i class="fa fa-trash"></i>
                                    </button>
                                </div>
                                <div class="text-xs text-gray-500 mt-1">2023-06-10 地基施工</div>
                            </div>
                            
                            <!-- 示例照片2 -->
                            <div class="relative group">
                                <img src="https://picsum.photos/seed/construction2/300/200" alt="施工照片" class="w-full h-40 object-cover rounded-lg">
                                <div class="absolute inset-0 bg-black/50 rounded-lg opacity-0 group-hover:opacity-100 transition-custom flex items-center justify-center">
                                    <button class="text-white bg-white/20 p-2 rounded-full mx-1 hover:bg-white/30">
                                        <i class="fa fa-eye"></i>
                                    </button>
                                    <button class="text-white bg-white/20 p-2 rounded-full mx-1 hover:bg-white/30">
                                        <i class="fa fa-trash"></i>
                                    </button>
                                </div>
                                <div class="text-xs text-gray-500 mt-1">2023-06-12 墙体砌筑</div>
                            </div>
                            
                            <!-- 示例照片3 -->
                            <div class="relative group">
                                <img src="https://picsum.photos/seed/construction3/300/200" alt="施工照片" class="w-full h-40 object-cover rounded-lg">
                                <div class="absolute inset-0 bg-black/50 rounded-lg opacity-0 group-hover:opacity-100 transition-custom flex items-center justify-center">
                                    <button class="text-white bg-white/20 p-2 rounded-full mx-1 hover:bg-white/30">
                                        <i class="fa fa-eye"></i>
                                    </button>
                                    <button class="text-white bg-white/20 p-2 rounded-full mx-1 hover:bg-white/30">
                                        <i class="fa fa-trash"></i>
                                    </button>
                                </div>
                                <div class="text-xs text-gray-500 mt-1">2023-06-15 屋顶施工</div>
                            </div>
                        </div>
                        
                        <div class="mt-6 text-center">
                            <button class="text-accent hover:underline flex items-center mx-auto">
                                <i class="fa fa-th-large mr-1"></i> 查看更多照片
                            </button>
                        </div>
                    </div>
                    
                    <!-- 日报周报区域 (默认隐藏) -->
                    <div id="reportsSection" class="hidden">
                        <div class="space-y-4">
                            <!-- 周报表 -->
                            <div class="border border-gray-200 rounded-lg p-4 hover:border-accent transition-custom">
                                <div class="flex justify-between items-center mb-2">
                                    <div class="font-medium">第24周施工周报</div>
                                    <div class="text-sm text-gray-500">2023-06-12</div>
                                </div>
                                <p class="text-sm text-gray-600 mb-3">本周完成了墙体砌筑工作，进度符合计划，下周将开始屋顶施工准备。</p>
                                <div class="flex justify-end">
                                    <a href="#" class="text-accent text-sm hover:underline flex items-center">
                                        <i class="fa fa-file-text-o mr-1"></i> 查看详情
                                    </a>
                                </div>
                            </div>
                            
                            <!-- 日报表 -->
                            <div class="border border-gray-200 rounded-lg p-4 hover:border-accent transition-custom">
                                <div class="flex justify-between items-center mb-2">
                                    <div class="font-medium">6月15日施工日报</div>
                                    <div class="text-sm text-gray-500">2023-06-15</div>
                                </div>
                                <p class="text-sm text-gray-600 mb-3">今日完成屋顶框架搭建，材料准备充足，明日继续进行屋顶铺设工作。</p>
                                <div class="flex justify-end">
                                    <a href="#" class="text-accent text-sm hover:underline flex items-center">
                                        <i class="fa fa-file-text-o mr-1"></i> 查看详情
                                    </a>
                                </div>
                            </div>
                        </div>
                        
                        <div class="mt-6">
                            <button class="w-full border border-accent text-accent py-2 px-4 rounded-md hover:bg-accent/5 transition-custom flex items-center justify-center">
                                <i class="fa fa-plus mr-2"></i> 新建日报/周报
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. 村自建房指导模块 -->
    <section id="housing" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-gray-800 mb-3">村自建房指导</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">提供自建房相关的科普知识、政策解读和技术指导，帮助村民科学建房</p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- 文章列表 -->
                <div class="lg:col-span-2 space-y-6">
                    <!-- 文章1 -->
                    <article class="bg-white rounded-xl overflow-hidden card-shadow hover:shadow-lg transition-custom">
                        <div class="md:flex">
                            <div class="md:w-1/3">
                                <img src="https://picsum.photos/seed/housing1/600/400" alt="自建房地基知识" class="h-full w-full object-cover">
                            </div>
                            <div class="p-6 md:w-2/3">
                                <div class="flex items-center text-sm text-gray-500 mb-2">
                                    <span class="flex items-center"><i class="fa fa-folder-o mr-1"></i> 地基建设</span>
                                    <span class="mx-2">•</span>
                                    <span class="flex items-center"><i class="fa fa-calendar-o mr-1"></i> 2023-06-01</span>
                                </div>
                                <h3 class="text-xl font-semibold mb-2 hover:text-purple-600 transition-custom">农村自建房地基施工要点与常见问题</h3>
                                <p class="text-gray-600 mb-4 line-clamp-2">地基是房屋的基础，直接关系到房屋的安全性和耐久性。本文详细介绍了农村自建房中常见的地基类型、施工要点以及需要注意的常见问题...</p>
                                <a href="#" class="text-purple-600 hover:underline flex items-center">
                                    <span>阅读全文</span>
                                    <i class="fa fa-long-arrow-right ml-2"></i>
                                </a>
                            </div>
                        </div>
                    </article>
                    
                    <!-- 文章2 -->
                    <article class="bg-white rounded-xl overflow-hidden card-shadow hover:shadow-lg transition-custom">
                        <div class="md:flex">
                            <div class="md:w-1/3">
                                <img src="https://picsum.photos/seed/housing2/600/400" alt="自建房节能设计" class="h-full w-full object-cover">
                            </div>
                            <div class="p-6 md:w-2/3">
                                <div class="flex items-center text-sm text-gray-500 mb-2">
                                    <span class="flex items-center"><i class="fa fa-folder-o mr-1"></i> 节能设计</span>
                                    <span class="mx-2">•</span>
                                    <span class="flex items-center"><i class="fa fa-calendar-o mr-1"></i> 2023-05-25</span>
                                </div>
                                <h3 class="text-xl font-semibold mb-2 hover:text-purple-600 transition-custom">农村自建房节能设计与材料选择</h3>
                                <p class="text-gray-600 mb-4 line-clamp-2">随着能源成本的上升，农村自建房的节能设计越来越受到重视。本文从墙体保温、门窗选择、屋顶隔热等方面介绍了节能设计的要点...</p>
                                <a href="#" class="text-purple-600 hover:underline flex items-center">
                                    <span>阅读全文</span>
                                    <i class="fa fa-long-arrow-right ml-2"></i>
                                </a>
                            </div>
                        </div>
                    </article>
                    
                    <!-- 文章3 -->
                    <article class="bg-white rounded-xl overflow-hidden card-shadow hover:shadow-lg transition-custom">
                        <div class="md:flex">
                            <div class="md:w-1/3">
                                <img src="https://picsum.photos/seed/housing3/600/400" alt="自建房政策" class="h-full w-full object-cover">
                            </div>
                            <div class="p-6 md:w-2/3">
                                <div class="flex items-center text-sm text-gray-500 mb-2">
                                    <span class="flex items-center"><i class="fa fa-folder-o mr-1"></i> 政策解读</span>
                                    <span class="mx-2">•</span>
                                    <span class="flex items-center"><i class="fa fa-calendar-o mr-1"></i> 2023-05-18</span>
                                </div>
                                <h3 class="text-xl font-semibold mb-2 hover:text-purple-600 transition-custom">2023年农村自建房最新政策解读</h3>
                                <p class="text-gray-600 mb-4 line-clamp-2">近年来，国家对农村自建房的管理日益规范。本文详细解读了2023年农村自建房的最新政策要求，包括审批流程、面积标准、层高限制等...</p>
                                <a href="#" class="text-purple-600 hover:underline flex items-center">
                                    <span>阅读全文</span>
                                    <i class="fa fa-long-arrow-right ml-2"></i>
                                </a>
                            </div>
                        </div>
                    </article>
                    
                    <!-- 加载更多 -->
                    <div class="text-center">
                        <button class="bg-white border border-gray-300 text-gray-700 py-2 px-6 rounded-md hover:bg-gray-50 transition-custom flex items-center mx-auto">
                            <i class="fa fa-refresh mr-2"></i> 加载更多文章
                        </button>
                    </div>
                </div>
                
                <!-- 侧边栏 -->
                <div class="space-y-6">
                    <!-- 分类导航 -->
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-lg font-semibold mb-4 flex items-center">
                            <i class="fa fa-th-list text-purple-600 mr-2"></i> 文章分类
                        </h3>
                        <ul class="space-y-2">
                            <li>
                                <a href="#" class="flex justify-between items-center py-2 px-3 rounded-lg hover:bg-gray-50 transition-custom">
                                    <span class="flex items-center"><i class="fa fa-angle-right text-purple-600 mr-2"></i> 政策法规</span>
                                    <span class="bg-gray-100 text-gray-600 text-xs px-2 py-1 rounded-full">12</span>
                                </a>
                            </li>
                            <li>
                                <a href="#" class="flex justify-between items-center py-2 px-3 rounded-lg hover:bg-gray-50 transition-custom">
                                    <span class="flex items-center"><i class="fa fa-angle-right text-purple-600 mr-2"></i> 设计规划</span>
                                    <span class="bg-gray-100 text-gray-600 text-xs px-2 py-1 rounded-full">8</span>
                                </a>
                            </li>
                            <li>
                                <a href="#" class="flex justify-between items-center py-2 px-3 rounded-lg hover:bg-gray-50 transition-custom">
                                    <span class="flex items-center"><i class="fa fa-angle-right text-purple-600 mr-2"></i> 施工技术</span>
                                    <span class="bg-gray-100 text-gray-600 text-xs px-2 py-1 rounded-full">15</span>
                                </a>
                            </li>
                            <li>
                                <a href="#" class="flex justify-between items-center py-2 px-3 rounded-lg hover:bg-gray-50 transition-custom">
                                    <span class="flex items-center"><i class="fa fa-angle-right text-purple-600 mr-2"></i> 材料选择</span>
                                    <span class="bg-gray-100 text-gray-600 text-xs px-2 py-1 rounded-full">9</span>
                                </a>
                            </li>
                            <li>
                                <a href="#" class="flex justify-between items-center py-2 px-3 rounded-lg hover:bg-gray-50 transition-custom">
                                    <span class="flex items-center"><i class="fa fa-angle-right text-purple-600 mr-2"></i> 安全常识</span>
                                    <span class="bg-gray-100 text-gray-600 text-xs px-2 py-1 rounded-full">7</span>
                                </a>
                            </li>
                        </ul>
                    </div>
                    
                    <!-- 上传文章 -->
                    <div class="bg-white rounded-xl p-6 card-shadow">
                        <h3 class="text-lg font-semibold mb-4 flex items-center">
                            <i class="fa fa-pencil text-purple-600 mr-2"></i> 上传文章
                        </h3>
                        <p class="text-sm text-gray-600 mb-4">分享您的自建房经验和知识，帮助更多村民</p>
                        
                        <form>
                            <div class="mb-3">
                                <label class="block text-sm font-medium text-gray-700 mb-1">文章标题</label>
                                <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-purple-600 focus:border-transparent" placeholder="请输入文章标题">
                            </div>
                            
                            <div class="mb-3">
                                <label class="block text-sm font-medium text-gray-700 mb-1">所属分类</label>
                                <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-purple-600 focus:border-transparent">
                                    <option>请选择分类</option>
                                    <option>政策法规</option>
                                    <option>设计规划</option>
                                    <option>施工技术</option>
                                    <option>材料选择</option>
                                    <option>安全常识</option>
                                </select>
                            </div>
                            
                            <div class="mb-3">
                                <label class="block text-sm font-medium text-gray-700 mb-1">文章摘要</label>
                                <textarea class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-purple-600 focus:border-transparent" rows="2" placeholder="请输入文章摘要"></textarea>
                            </div>
                            
                            <div class="mb-4">
                                <label class="block text-sm font-medium text-gray-700 mb-1">文章内容</label>
                                <textarea class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-purple-600 focus:border-transparent" rows="4" placeholder="请输入文章内容..."></textarea>
                            </div>
                            
                            <button type="button" class="w-full bg-purple-600 text-white py-2 px-4 rounded-md hover:bg-purple-700 transition-custom">
                                发布文章
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. AI咨询模块 -->
    <section id="ai" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-gray-800 mb-3">AI智能咨询</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">有任何问题都可以向AI咨询，获取专业解答和建议</p>
            </div>
            
            <div class="max-w-3xl mx-auto">
                <div class="bg-white rounded-xl card-shadow overflow-hidden">
                    <!-- AI聊天界面 -->
                    <div class="border-b border-gray-200 p-4 bg-teal-50">
                        <div class="flex items-center">
                            <div class="w-10 h-10 bg-teal-500 rounded-full flex items-center justify-center text-white mr-3">
                                <i class="fa fa-robot"></i>
                            </div>
                            <div>
                                <div class="font-medium">乡村服务AI助手</div>
                                <div class="text-xs text-gray-500">正在为您提供服务...</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- 聊天内容区域 -->
                    <div id="chatMessages" class="p-4 h-96 overflow-y-auto space-y-4">
                        <!-- AI回复示例 -->
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-teal-500 rounded-full flex items-center justify-center text-white text-sm mr-3 mt-1 flex-shrink-0">
                                <i class="fa fa-robot"></i>
                            </div>
                            <div class="bg-gray-100 rounded-lg rounded-tl-none px-4 py-3 max-w-[80%]">
                                <p>您好！我是乡村服务AI助手，请问有什么可以帮助您的吗？无论是自建房咨询、环境问题还是能耗管理，我都会尽力为您解答。</p>
                            </div>
                        </div>
                        
                        <!-- 用户问题示例 -->
                        <div class="flex items-start justify-end">
                            <div class="bg-teal-500 text-white rounded-lg rounded-tr-none px-4 py-3 max-w-[80%]">
                                <p>农村自建房需要办理哪些手续？</p>
                            </div>
                            <div class="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center text-white text-sm ml-3 mt-1 flex-shrink-0">
                                <i class="fa fa-user"></i>
                            </div>
                        </div>
                        
                        <!-- AI回复示例 -->
                        <div class="flex items-start">
                            <div class="w-8 h-8 bg-teal-500 rounded-full flex items-center justify-center text-white text-sm mr-3 mt-1 flex-shrink-0">
                                <i class="fa fa-robot"></i>
                            </div>
                            <div class="bg-gray-100 rounded-lg rounded-tl-none px-4 py-3 max-w-[80%]">
                                <p>农村自建房一般需要办理以下手续：</p>
                                <ol class="list-decimal pl-5 mt-2 space-y-1">
                                    <li>宅基地使用权申请和审批</li>
                                    <li>乡村建设规划许可证</li>
                                    <li>施工许可证（部分地区）</li>
                                    <li>房屋产权登记手续</li>
                                </ol>
                                <p class="mt-2">具体要求可能因地区而异，建议咨询当地村委会或乡镇政府部门。</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- 输入区域 -->
                    <div class="p-4 border-t border-gray-200">
                        <form id="chatForm" class="flex">
                            <input type="text" id="userInput" placeholder="请输入您的问题..." class="flex-1 px-4 py-2 border border-gray-300 rounded-l-md focus:outline-none focus:ring-2 focus:ring-teal-500 focus:border-transparent">
                            <button type="submit" class="bg-teal-500 text-white px-4 py-2 rounded-r-md hover:bg-teal-600 transition-custom">
                                <i class="fa fa-paper-plane"></i>
                            </button>
                        </form>
                        <div class="flex flex-wrap gap-2 mt-3">
                            <span class="text-xs bg-gray-100 px-2 py-1 rounded-full cursor-pointer hover:bg-gray-200 transition-custom">自建房成本估算</span>
                            <span class="text-xs bg-gray-100 px-2 py-1 rounded-full cursor-pointer hover:bg-gray-200 transition-custom">如何节约用电</span>
                            <span class="text-xs bg-gray-100 px-2 py-1 rounded-full cursor-pointer hover:bg-gray-200 transition-custom">地基施工要点</span>
                            <span class="text-xs bg-gray-100 px-2 py-1 rounded-full cursor-pointer hover:bg-gray-200 transition-custom">房屋朝向选择</span>
                        </div>
                    </div>
                </div>
                
                <!-- AI功能说明 -->
                <div class="mt-8 bg-gray-50 rounded-xl p-6 card-shadow">
                    <h3 class="text-lg font-semibold mb-3 flex items-center">
                        <i class="fa fa-info-circle text-teal-500 mr-2"></i> AI咨询功能说明
                    </h3>
                    <ul class="space-y-2 text-gray-600 text-sm">
                        <li class="flex items-start">
                            <i class="fa fa-check-circle text-teal-500 mt-1 mr-2"></i>
                            <span>可以咨询农村自建房相关的政策、技术、材料等问题</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa fa-check-circle text-teal-500 mt-1 mr-2"></i>
                            <span>能够提供能耗管理和节约建议</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa fa-check-circle text-teal-500 mt-1 mr-2"></i>
                            <span>可以解答环境监测相关的疑问</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa fa-exclamation-circle text-amber-500 mt-1 mr-2"></i>
                            <span>AI回答仅供参考，重要事项请咨询相关部门</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="bg-gray-800 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i class="fa fa-home text-primary text-2xl"></i>
                        <h3 class="text-xl font-bold">乡村综合服务平台</h3>
                    </div>
                    <p class="text-gray-400 mb-4">为乡村居民提供环境监测、能耗管理、施工记录、建房指导和AI咨询等全方位服务</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition-custom"><i class="fa fa-weixin text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition-custom"><i class="fa fa-weibo text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition-custom"><i class="fa fa-phone text-xl"></i></a>
                    </div>
                </div>
                
                <div>
                    <h4 class="text-lg font-semibold mb-4">快速链接</h4>
                    <ul class="space-y-2">
                        <li><a href="#home" class="text-gray-400 hover:text-white transition-custom">首页</a></li>
                        <li><a href="#environment" class="text-gray-400 hover:text-white transition-custom">环境检测</a></li>
                        <li><a href="#energy" class="text-gray-400 hover:text-white transition-custom">能耗管理</a></li>
                        <li><a href="#construction" class="text-gray-400 hover:text-white transition-custom">施工管理</a></li>
                        <li><a href="#housing" class="text-gray-400 hover:text-white transition-custom">建房指导</a></li>
                        <li><a href="#ai" class="text-gray-400 hover:text-white transition-custom">AI咨询</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-lg font-semibold mb-4">联系我们</h4>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fa fa-map-marker text-gray-400 mt-1 mr-3"></i>
                            <span class="text-gray-400">XX省XX市XX县XX村委会</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fa fa-phone text-gray-400 mr-3"></i>
                            <span class="text-gray-400">012-34567890</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fa fa-envelope-o text-gray-400 mr-3"></i>
                            <span class="text-gray-400">contact@example.com</span>
                        </li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center text-gray-500 text-sm">
                <p>© 2023 乡村综合服务平台 版权所有 | 非商业用途</p>
            </div>
        </div>
    </footer>

    <!-- 回到顶部按钮 -->
    <button id="backToTop" class="fixed bottom-6 right-6 bg-primary text-white w-12 h-12 rounded-full flex items-center justify-center shadow-lg opacity-0 invisible transition-all duration-300 hover:bg-primary/90">
        <i class="fa fa-arrow-up"></i>
    </button>

    <!-- JavaScript -->
    <script>
        // 导航菜单切换
        const menuBtn = document.getElementById('menuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        
        menuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
            menuBtn.innerHTML = mobileMenu.classList.contains('hidden') 
                ? '<i class="fa fa-bars text-xl"></i>' 
                : '<i class="fa fa-times text-xl"></i>';
        });
        
        // 导航栏滚动效果
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('py-2', 'shadow-lg');
                navbar.classList.remove('py-3', 'shadow-md');
            } else {
                navbar.classList.add('py-3', 'shadow-md');
                navbar.classList.remove('py-2', 'shadow-lg');
            }
        });
        
        // 回到顶部按钮
        const backToTopBtn = document.getElementById('backToTop');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 300) {
                backToTopBtn.classList.remove('opacity-0', 'invisible');
                backToTopBtn.classList.add('opacity-100', 'visible');
            } else {
                backToTopBtn.classList.add('opacity-0', 'invisible');
                backToTopBtn.classList.remove('opacity-100', 'visible');
            }
        });
        
        backToTopBtn.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });
        
        // 环境检测图表
        const envChartCtx = document.getElementById('envChart').getContext('2d');
        const envChart = new Chart(envChartCtx, {
            type: 'line',
            data: {
                labels: ['00:00', '04:00', '08:00', '12:00', '16:00', '20:00', '现在'],
                datasets: [
                    {
                        label: '温度 (°C)',
                        data: [22, 21, 23, 27, 28, 26, 26],
                        borderColor: '#EF4444',
                        backgroundColor: 'rgba(239, 68, 68, 0.1)',
                        tension: 0.4,
                        fill: true
                    },
                    {
                        label: '湿度 (%)',
                        data: [70, 72, 68, 60, 58, 62, 65],
                        borderColor: '#3B82F6',
                        backgroundColor: 'rgba(59, 130, 246, 0.1)',
                        tension: 0.4,
                        fill: true
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'top',
                    }
                },
                scales: {
                    y: {
                        beginAtZero: false
                    }
                }
            }
        });
        
        // 能耗饼图
        const energyPieChartCtx = document.getElementById('energyPieChart').getContext('2d');
        const energyPieChart = new Chart(energyPieChartCtx, {
            type: 'doughnut',
            data: {
                labels: ['电力消耗', '水资源消耗'],
                datasets: [{
                    data: [76, 24],
                    backgroundColor: [
                        '#EAB308',
                        '#3B82F6'
                    ],
                    borderWidth: 0
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                cutout: '70%',
                plugins: {
                    legend: {
                        display: false
                    }
                }
            }
        });
        
        // 刷新环境数据
        const refreshEnvData = document.getElementById('refreshEnvData');
        const temperature = document.getElementById('temperature');
        const humidity = document.getElementById('humidity');
        const updateTime = document.getElementById('updateTime');
        const envAssessment = document.getElementById('envAssessment');
        
        refreshEnvData.addEventListener('click', () => {
            // 显示加载状态
            refreshEnvData.innerHTML = '<i class="fa fa-spinner fa-spin mr-1"></i> 加载中...';
            refreshEnvData.disabled = true;
            
            // 模拟数据刷新
            setTimeout(() => {
                // 生成随机温度和湿度变化
                const currentTemp = parseInt(temperature.textContent);
                const currentHum = parseInt(humidity.textContent);
                
                const newTemp = (currentTemp + (Math.random() * 2 - 1)).toFixed(1);
                const newHum = Math.min(99, Math.max(30, currentHum + (Math.random() * 4 - 2))).toFixed(0);
                
                temperature.textContent = `${newTemp}°C`;
                humidity.textContent = `${newHum}%`;
                
                // 更新时间
                const now = new Date();
                updateTime.textContent = now.toLocaleString();
                
                // 更新评估
                let assessment = '';
                if (newTemp > 30) {
                    assessment = '当前环境温度较高，请注意防暑降温，适当增加灌溉频率。';
                } else if (newTemp < 15) {
                    assessment = '当前环境温度较低，请注意保暖，农作物可能需要采取防寒措施。';
                } else {
                    assessment = '当前环境温度适宜，';
                }
                
                if (newHum > 80) {
                    assessment += '湿度较高，请注意防范霉菌生长和病虫害。';
                } else if (newHum < 50) {
                    assessment += '湿度较低，请注意节约用水，同时保证农作物的水分供应。';
                } else {
                    assessment += '湿度适中，适合农作物生长和户外活动。';
                }
                
                envAssessment.textContent = assessment;
                
                // 恢复按钮状态
                refreshEnvData.innerHTML = '<i class="fa fa-refresh mr-1"></i> 刷新数据';
                refreshEnvData.disabled = false;
                
            }, 1000);
        });
        
        // 时间筛选按钮
        const timeFilterBtns = document.querySelectorAll('.time-filter-btn');
        timeFilterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                // 移除所有按钮的活跃状态
                timeFilterBtns.forEach(b => {
                    b.classList.remove('bg-primary', 'text-white');
                    b.classList.add('bg-gray-200', 'text-gray-700');
                });
                
                // 添加当前按钮的活跃状态
                btn.classList.remove('bg-gray-200', 'text-gray-700');
                btn.classList.add('bg-primary', 'text-white');
                
                // 根据选择的时间段更新图表数据
                const period = btn.getAttribute('data-period');
                let labels, tempData, humData;
                
                if (period === 'day') {
                    labels = ['00:00', '04:00', '08:00', '12:00', '16:00', '20:00', '现在'];
                    tempData = [22, 21, 23, 27, 28, 26, 26];
                    humData = [70, 72, 68, 60, 58, 62, 65];
                } else if (period === 'week') {
                    labels = ['周一', '周二', '周三', '周四', '周五', '周六', '周日'];
                    tempData = [24, 25, 26, 27, 25, 26, 26];
                    humData = [65, 63, 60, 58, 68, 65, 65];
                } else if (period === 'month') {
                    labels = ['第1周', '第2周', '第3周', '第4周'];
                    tempData = [22, 24, 25, 26];
                    humData = [70, 68, 65, 63];
                }
                
                // 更新图表数据
                envChart.data.labels = labels;
                envChart.data.datasets[0].data = tempData;
                envChart.data.datasets[1].data = humData;
                envChart.update();
            });
        });
        
        // 施工记录标签切换
        const reportTabBtns = document.querySelectorAll('.report-tab-btn');
        const photosSection = document.getElementById('photosSection');
        const reportsSection = document.getElementById('reportsSection');
        
        reportTabBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                // 移除所有按钮的活跃状态
                reportTabBtns.forEach(b => {
                    b.classList.remove('bg-accent', 'text-white');
                    b.classList.add('bg-gray-200', 'text-gray-700');
                });
                
                // 添加当前按钮的活跃状态
                btn.classList.remove('bg-gray-200', 'text-gray-700');
                btn.classList.add('bg-accent', 'text-white');
                
                // 显示对应的内容区域
                const type = btn.getAttribute('data-type');
                if (type === 'photos') {
                    photosSection.classList.remove('hidden');
                    reportsSection.classList.add('hidden');
                } else if (type === 'reports') {
                    photosSection.classList.add('hidden');
                    reportsSection.classList.remove('hidden');
                }
            });
        });
        
        // 照片上传区域
        const dropArea = document.getElementById('dropArea');
        const photoUpload = document.getElementById('photoUpload');
        
        dropArea.addEventListener('click', () => {
            photoUpload.click();
        });
        
        dropArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            dropArea.classList.add('border-accent');
        });
        
        dropArea.addEventListener('dragleave', () => {
            dropArea.classList.remove('border-accent');
        });
        
        dropArea.addEventListener('drop', (e) => {
            e.preventDefault();
            dropArea.classList.remove('border-accent');
            
            if (e.dataTransfer.files.length) {
                photoUpload.files = e.dataTransfer.files;
                handleFiles(photoUpload.files);
            }
        });
        
        photoUpload.addEventListener('change', () => {
            handleFiles(photoUpload.files);
        });
        
        function handleFiles(files) {
            // 这里只是模拟上传效果，实际项目中需要发送到服务器
            if (files.length) {
                alert(`已选择 ${files.length} 张照片，准备上传...`);
                // 实际应用中，这里会有AJAX上传逻辑
            }
        }
        
        // AI聊天功能
        const chatForm = document.getElementById('chatForm');
        const userInput = document.getElementById('userInput');
        const chatMessages = document.getElementById('chatMessages');
        
        chatForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const message = userInput.value.trim();
            
            if (message) {
                // 添加用户消息
                addMessage(message, 'user');
                
                // 清空输入框
                userInput.value = '';
                
                // 模拟AI回复
                setTimeout(() => {
                    const responses = [
                        "感谢您的提问。关于这个问题，我需要为您查阅相关资料...",
                        "您提出的问题很有针对性。根据我的了解，情况是这样的...",
                        "这个问题比较常见，解决方法主要有以下几点...",
                        "我理解您的需求了。针对这个情况，我建议您...",
                        "关于这个问题，不同地区可能有不同的规定，建议您结合当地实际情况咨询相关部门。"
                    ];
                    
                    const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                    addMessage(randomResponse, 'ai');
                }, 1000);
            }
        });
        
        // 快捷问题点击
        const quickQuestions = document.querySelectorAll('#ai .text-xs.bg-gray-100');
        quickQuestions.forEach(question => {
            question.addEventListener('click', () => {
                const message = question.textContent;
                userInput.value = message;
                chatForm.dispatchEvent(new Event('submit'));
            });
        });
        
        // 添加消息到聊天界面
        function addMessage(text, sender) {
            const messageDiv = document.createElement('div');
            messageDiv.className = sender === 'user' ? 'flex items-start justify-end' : 'flex items-start';
            
            if (sender === 'user') {
                messageDiv.innerHTML = `
                    <div class="bg-teal-500 text-white rounded-lg rounded-tr-none px-4 py-3 max-w-[80%]">
                        <p>${text}</p>
                    </div>
                    <div class="w-8 h-8 bg-gray-300 rounded-full flex items-center justify-center text-white text-sm ml-3 mt-1 flex-shrink-0">
                        <i class="fa fa-user"></i>
                    </div>
                `;
            } else {
                messageDiv.innerHTML = `
                    <div class="w-8 h-8 bg-teal-500 rounded-full flex items-center justify-center text-white text-sm mr-3 mt-1 flex-shrink-0">
                        <i class="fa fa-robot"></i>
                    </div>
                    <div class="bg-gray-100 rounded-lg rounded-tl-none px-4 py-3 max-w-[80%]">
                        <p>${text}</p>
                    </div>
                `;
            }
            
            chatMessages.appendChild(messageDiv);
            // 滚动到底部
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }
        
        // 页面加载完成后的动画
        window.addEventListener('load', () => {
            document.querySelectorAll('section > div > div:first-child').forEach((el, index) => {
                setTimeout(() => {
                    el.classList.add('animate-fadeIn');
                }, 100 * index);
            });
        });
    </script>
</body>
</html>
