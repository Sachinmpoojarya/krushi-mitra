<html>
  <head>
    <link rel="preconnect" href="https://fonts.gstatic.com/" crossorigin="" />
    <link
      rel="stylesheet"
      as="style"
      onload="this.rel='stylesheet'"
      href="https://fonts.googleapis.com/css2?display=swap&amp;family=Lexend%3Awght%40400%3B500%3B700%3B900&amp;family=Noto+Sans%3Awght%40400%3B500%3B700%3B900"
    />

    <title>Krushi Mitra - AI-Powered Farming Assistant</title>
    <link rel="icon" type="image/x-icon" href="data:image/x-icon;base64," />

    <script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
    <style>
      .hero-bg {
        background: linear-gradient(135deg, #f8fcf8 0%, #e7f3e7 100%);
      }
      .otp-input {
        width: 45px !important;
        height: 45px !important;
        text-align: center;
        font-size: 1.5rem;
        font-weight: bold;
      }
      .fade-in {
        animation: fadeIn 0.5s ease-in;
      }
      @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
      }
      .dashboard-card {
        background: linear-gradient(135deg, #ffffff 0%, #f8fcf8 100%);
        border: 2px solid #cfe7cf;
        transition: all 0.3s ease;
      }
      .dashboard-card:hover {
        border-color: #13ec13;
        transform: translateY(-4px);
        box-shadow: 0 8px 16px rgba(19, 236, 19, 0.1);
      }
      .admin-header {
        background: linear-gradient(135deg, #228c45 0%, #13ec13 100%);
      }
      table tbody tr:nth-child(even) {
        background-color: #f8fcf8;
      }
      table tbody tr:hover {
        background-color: #e7f3e7 !important;
      }
      .status-badge {
        display: inline-block;
        padding: 0.25rem 0.75rem;
        border-radius: 9999px;
        font-size: 0.75rem;
        font-weight: bold;
      }
      .feature-card {
        transition: all 0.3s ease;
        cursor: pointer;
      }
      .feature-card:hover {
        transform: translateY(-5px);
      }
      .feature-card.glow {
        animation: glowPulse 0.8s ease-out;
        box-shadow: 0 0 30px rgba(19, 236, 19, 0.6), 0 0 50px rgba(19, 236, 19, 0.3);
        border-color: #13ec13 !important;
      }
      @keyframes glowPulse {
        0% {
          box-shadow: 0 0 0 rgba(19, 236, 19, 0.8);
        }
        50% {
          box-shadow: 0 0 40px rgba(19, 236, 19, 0.6), 0 0 60px rgba(19, 236, 19, 0.3);
        }
        100% {
          box-shadow: 0 0 20px rgba(19, 236, 19, 0.3), 0 0 30px rgba(19, 236, 19, 0.1);
        }
      }
    </style>
  </head>
  <body>
    <!-- Admin Login Modal -->
    <div id="adminLoginModal" class="fixed inset-0 bg-black bg-opacity-70 hidden flex items-center justify-center z-50 fade-in" style='font-family: Lexend, "Noto Sans", sans-serif;'>
      <div class="bg-white rounded-2xl p-8 w-full max-w-md mx-4 shadow-2xl">
        <div class="flex justify-center mb-6">
          <div class="size-8">
            <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M24 4C25.7818 14.2173 33.7827 22.2182 44 24C33.7827 25.7818 25.7818 33.7827 24 44C22.2182 33.7827 14.2173 25.7818 4 24C14.2173 22.2182 22.2182 14.2173 24 4Z" fill="#13ec13"></path>
            </svg>
          </div>
        </div>
        <h2 class="text-2xl font-bold text-center text-[#0d1b0d] mb-2">Admin Login</h2>
        <p class="text-center text-[#4c9a4c] text-sm mb-6">Krushi Mitra Dashboard Access</p>
        
        <div class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-[#0d1b0d] mb-2">Admin ID</label>
            <input 
              type="text" 
              id="adminIdInput"
              placeholder="Enter Admin ID" 
              class="w-full px-4 py-2 border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-[#0d1b0d] mb-2">Password</label>
            <input 
              type="password" 
              id="adminPasswordInput"
              placeholder="Enter Password" 
              class="w-full px-4 py-2 border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]"
            />
          </div>

          <button 
            onclick="verifyAdminLogin()"
            class="w-full flex items-center justify-center overflow-hidden rounded-lg h-10 px-4 bg-[#13ec13] text-[#0d1b0d] text-sm font-bold leading-normal tracking-[0.015em] hover:bg-[#0dcc0d] transition"
          >
            <span class="truncate">Login to Dashboard</span>
          </button>
        </div>

        <p class="text-center text-xs text-[#4c9a4c] mt-6">
          <a href="#" class="underline hover:text-[#0d1b0d]">Need help accessing your account?</a>
        </p>
      </div>
    </div>

    <!-- Admin Panel Modal -->
    <div id="adminPanel" class="fixed inset-0 bg-black bg-opacity-50 hidden z-50 fade-in" style='font-family: Lexend, "Noto Sans", sans-serif;'>
      <div class="w-full h-screen flex flex-col bg-[#f8fcf8]">
        <!-- Admin Header -->
        <div class="admin-header text-white px-10 py-6 flex items-center justify-between">
          <div class="flex items-center gap-4">
            <div class="size-6">
              <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M24 4C25.7818 14.2173 33.7827 22.2182 44 24C33.7827 25.7818 25.7818 33.7827 24 44C22.2182 33.7827 14.2173 25.7818 4 24C14.2173 22.2182 22.2182 14.2173 24 4Z" fill="currentColor"></path>
              </svg>
            </div>
            <h1 class="text-2xl font-bold">Krushi Mitra Admin Dashboard</h1>
          </div>
          <button onclick="closeAdminPanel()" class="text-white hover:bg-white hover:bg-opacity-20 px-4 py-2 rounded-lg transition text-xl font-bold">✕</button>
        </div>

        <!-- Admin Content -->
        <div class="flex-1 overflow-auto">
          <div class="max-w-7xl mx-auto px-10 py-10">
            <!-- Main Unified Dashboard Card -->
            <div class="dashboard-card p-8 rounded-2xl shadow-lg mb-10">
              <!-- Top Section: Key Info -->
              <div class="grid grid-cols-1 md:grid-cols-5 gap-6 mb-10 pb-10 border-b border-[#cfe7cf]">
                <!-- Admin Info -->
                <div class="bg-gradient-to-br from-[#13ec13] to-[#228c45] rounded-xl p-6 text-white">
                  <p class="text-sm font-medium opacity-90 mb-2">Admin ID</p>
                  <h3 class="text-2xl font-bold mb-1">KM-2026-001</h3>
                  <p class="text-xs opacity-75">Rajesh Kumar</p>
                </div>

                <!-- Location & Date -->
                <div class="bg-gradient-to-br from-[#228c45] to-[#13ec13] rounded-xl p-6 text-white">
                  <p class="text-sm font-medium opacity-90 mb-2">Location</p>
                  <h3 class="text-xl font-bold mb-1">Maharashtra</h3>
                  <p class="text-xs opacity-75">Pune Region</p>
                </div>

                <!-- Current Date -->
                <div class="bg-gradient-to-br from-[#0d1b0d] to-[#228c45] rounded-xl p-6 text-white">
                  <p class="text-sm font-medium opacity-90 mb-2">Current Date</p>
                  <h3 id="dashDate" class="text-lg font-bold mb-1"></h3>
                  <p id="dashTime" class="text-xs opacity-75"></p>
                </div>

                <!-- Total Users -->
                <div class="bg-gradient-to-br from-[#13ec13] to-[#0d1b0d] rounded-xl p-6 text-white">
                  <p class="text-sm font-medium opacity-90 mb-2">Total Farmers</p>
                  <h3 class="text-3xl font-bold">12,453</h3>
                  <p class="text-xs opacity-75 mt-1">Active Users</p>
                </div>

                <!-- Today's Active -->
                <div class="bg-gradient-to-br from-[#228c45] to-[#0d1b0d] rounded-xl p-6 text-white">
                  <p class="text-sm font-medium opacity-90 mb-2">Today Online</p>
                  <h3 class="text-3xl font-bold">3,421</h3>
                  <p class="text-xs opacity-75 mt-1">Active Now</p>
                </div>
              </div>

              <!-- Subscription Stats -->
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-10 pb-10 border-b border-[#cfe7cf]">
                <!-- Free Users -->
                <div class="bg-gradient-to-br from-[#e7f3e7] to-[#f8fcf8] rounded-xl p-6 border-2 border-[#cfe7cf]">
                  <div class="flex items-center justify-between mb-4">
                    <div>
                      <p class="text-[#4c9a4c] text-sm font-medium mb-1">FREE Plan Users</p>
                      <h3 class="text-4xl font-bold text-[#13ec13]">8,745</h3>
                    </div>
                    <div class="size-16 bg-[#13ec13] rounded-full flex items-center justify-center">
                      <span class="text-white text-2xl font-bold">₹0</span>
                    </div>
                  </div>
                  <p class="text-[#4c9a4c] text-sm">70% of active farmers using free plan</p>
                  <div class="mt-4 pt-4 border-t border-[#cfe7cf]">
                    <p class="text-[#0d1b0d] font-medium mb-2">Features:</p>
                    <ul class="text-xs text-[#4c9a4c] space-y-1">
                      <li>✓ Basic AI chatbot</li>
                      <li>✓ Limited crop info</li>
                      <li>✓ Community support</li>
                    </ul>
                  </div>
                </div>

                <!-- Premium Users -->
                <div class="bg-gradient-to-br from-[#fff8e7] to-[#fffcf8] rounded-xl p-6 border-2 border-[#FFD700]">
                  <div class="flex items-center justify-between mb-4">
                    <div>
                      <p class="text-[#8B7500] text-sm font-medium mb-1">PREMIUM Plan Users</p>
                      <h3 class="text-4xl font-bold text-[#FFD700]">3,708</h3>
                    </div>
                    <div class="size-16 bg-[#FFD700] rounded-full flex items-center justify-center">
                      <span class="text-[#0d1b0d] text-2xl font-bold">₹499</span>
                    </div>
                  </div>
                  <p class="text-[#8B7500] text-sm">30% of active farmers using premium plan</p>
                  <div class="mt-4 pt-4 border-t border-[#FFD700]">
                    <p class="text-[#0d1b0d] font-medium mb-2">Features:</p>
                    <ul class="text-xs text-[#8B7500] space-y-1">
                      <li>✓ Advanced AI agent</li>
                      <li>✓ Detailed crop info</li>
                      <li>✓ Priority support</li>
                    </ul>
                  </div>
                </div>
              </div>

              <!-- Additional Dashboard Features -->
              <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10 pb-10 border-b border-[#cfe7cf]">
                <!-- Revenue Stats -->
                <div class="bg-gradient-to-br from-[#fff8e7] to-[#fffcf8] rounded-xl p-6 border-2 border-[#FFD700]">
                  <div class="flex items-center justify-between mb-3">
                    <p class="text-[#8B7500] text-sm font-medium">Monthly Revenue</p>
                    <div class="size-10 bg-[#FFD700] rounded-lg flex items-center justify-center">₹</div>
                  </div>
                  <h3 class="text-3xl font-bold text-[#FFD700] mb-2">₹1,81,492</h3>
                  <p class="text-xs text-[#8B7500]">From Premium Subscriptions</p>
                  <div class="mt-3 pt-3 border-t border-[#FFD700]"><p class="text-xs text-[#8B7500]">↑ 12% from last month</p></div>
                </div>

                <!-- Engagement Rate -->
                <div class="bg-gradient-to-br from-[#e7f3e7] to-[#f8fcf8] rounded-xl p-6 border-2 border-[#13ec13]">
                  <div class="flex items-center justify-between mb-3">
                    <p class="text-[#4c9a4c] text-sm font-medium">Engagement Rate</p>
                    <div class="size-10 bg-[#13ec13] rounded-lg flex items-center justify-center">📊</div>
                  </div>
                  <h3 class="text-3xl font-bold text-[#228c45] mb-2">87.5%</h3>
                  <p class="text-xs text-[#4c9a4c]">Active user participation this week</p>
                  <div class="mt-3 pt-3 border-t border-[#13ec13]"><p class="text-xs text-[#4c9a4c]">↑ 5% from last week</p></div>
                </div>

                <!-- New Signups -->
                <div class="bg-gradient-to-br from-[#f0e7ff] to-[#faf8ff] rounded-xl p-6 border-2 border-[#9966FF]">
                  <div class="flex items-center justify-between mb-3">
                    <p class="text-[#5533AA] text-sm font-medium">New Signups</p>
                    <div class="size-10 bg-[#9966FF] rounded-lg flex items-center justify-center">👥</div>
                  </div>
                  <h3 class="text-3xl font-bold text-[#9966FF] mb-2">247</h3>
                  <p class="text-xs text-[#5533AA]">This week (7 days)</p>
                  <div class="mt-3 pt-3 border-t border-[#9966FF]"><p class="text-xs text-[#5533AA]">Avg: 35 per day</p></div>
                </div>
              </div>

              <!-- User List Table -->
              <div class="mb-8">
                <h3 class="text-2xl font-bold text-[#0d1b0d] mb-6">User Details & Performance</h3>
                <div class="overflow-x-auto rounded-xl border-2 border-[#cfe7cf]">
                  <table class="w-full">
                    <thead>
                      <tr class="bg-gradient-to-r from-[#228c45] to-[#13ec13] text-white">
                        <th class="px-4 py-3 text-left font-bold">User ID</th>
                        <th class="px-4 py-3 text-left font-bold">User Name</th>
                        <th class="px-4 py-3 text-left font-bold">Location</th>
                        <th class="px-4 py-3 text-left font-bold">Crop</th>
                        <th class="px-4 py-3 text-left font-bold">Plan</th>
                        <th class="px-4 py-3 text-left font-bold">Join Date</th>
                        <th class="px-4 py-3 text-left font-bold">Status</th>
                      </tr>
                    </thead>
                    <tbody>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-001</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Rajesh Kumar</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Maharashtra</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Wheat</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#FFD700] text-[#0d1b0d] px-3 py-1 rounded-full text-xs font-bold">Premium</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Jan 15, 2025</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-002</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Priya Singh</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Punjab</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Rice</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#e7f3e7] text-[#228c45] px-3 py-1 rounded-full text-xs font-bold">Free</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Dec 01, 2024</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-003</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Amit Patel</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Gujarat</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Cotton</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#FFD700] text-[#0d1b0d] px-3 py-1 rounded-full text-xs font-bold">Premium</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Jan 08, 2025</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-004</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Sunita Verma</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Haryana</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Corn</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#e7f3e7] text-[#228c45] px-3 py-1 rounded-full text-xs font-bold">Free</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Nov 20, 2024</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-005</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Deepak Reddy</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Telangana</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Sugarcane</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#FFD700] text-[#0d1b0d] px-3 py-1 rounded-full text-xs font-bold">Premium</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Jan 02, 2025</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-006</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Ramesh Joshi</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Karnataka</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Millet</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#e7f3e7] text-[#228c45] px-3 py-1 rounded-full text-xs font-bold">Free</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Oct 30, 2024</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-007</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Vansh Malhotra</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Uttarakhand</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Tomato</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#FFD700] text-[#0d1b0d] px-3 py-1 rounded-full text-xs font-bold">Premium</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Jan 10, 2025</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-008</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Karan Deshmukh</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Maharashtra</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Onion</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#e7f3e7] text-[#228c45] px-3 py-1 rounded-full text-xs font-bold">Free</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Dec 15, 2024</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-009</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Sarvesh Nair</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Kerala</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Pepper</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#FFD700] text-[#0d1b0d] px-3 py-1 rounded-full text-xs font-bold">Premium</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Jan 05, 2025</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-010</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Mohan Singh</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Rajasthan</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Barley</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#e7f3e7] text-[#228c45] px-3 py-1 rounded-full text-xs font-bold">Free</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Nov 10, 2024</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#228c45] font-bold">🟡 Idle</span></td>
                      </tr>
                      <tr class="border-b border-[#cfe7cf] hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-011</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Anirudh Kumar</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Uttar Pradesh</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Chickpea</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#FFD700] text-[#0d1b0d] px-3 py-1 rounded-full text-xs font-bold">Premium</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Jan 12, 2025</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                      <tr class="hover:bg-[#f8fcf8] transition">
                        <td class="px-4 py-3 text-sm text-[#0d1b0d] font-medium">KM-012</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Pavan Reddy</td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">📍 Andhra Pradesh</td>
                        <td class="px-4 py-3 text-sm text-[#0d1b0d]">Peanut</td>
                        <td class="px-4 py-3 text-sm"><span class="bg-[#e7f3e7] text-[#228c45] px-3 py-1 rounded-full text-xs font-bold">Free</span></td>
                        <td class="px-4 py-3 text-sm text-[#4c9a4c]">Dec 22, 2024</td>
                        <td class="px-4 py-3 text-sm"><span class="text-[#13ec13] font-bold">🟢 Active</span></td>
                      </tr>
                    </tbody>
                  </table>
                </div>

                <div class="mt-6 flex justify-center gap-4">
                  <button class="px-6 py-2 bg-[#13ec13] text-[#0d1b0d] rounded-lg font-bold hover:bg-[#0dcc0d] transition">
                    📊 View All Users (12,453)
                  </button>
                  <button class="px-6 py-2 bg-[#228c45] text-white rounded-lg font-bold hover:bg-[#1a6d35] transition">
                    📥 Export Report
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Login Modal -->
    <div id="loginModal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50 fade-in" style='font-family: Lexend, "Noto Sans", sans-serif;'>
      <div class="bg-white rounded-2xl p-8 w-full max-w-md mx-4 shadow-2xl">
        <div class="flex justify-center mb-6">
          <div class="size-8">
            <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path
                d="M24 4C25.7818 14.2173 33.7827 22.2182 44 24C33.7827 25.7818 25.7818 33.7827 24 44C22.2182 33.7827 14.2173 25.7818 4 24C14.2173 22.2182 22.2182 14.2173 24 4Z"
                fill="#13ec13"
              ></path>
            </svg>
          </div>
        </div>
        <h2 class="text-2xl font-bold text-center text-[#0d1b0d] mb-2">Welcome to Krushi Mitra</h2>
        <p class="text-center text-[#4c9a4c] text-sm mb-6">Your AI farming assistant</p>
        
        <!-- Phone Number Step -->
        <div id="phoneStep" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-[#0d1b0d] mb-2">Phone Number</label>
            <div class="flex gap-2">
              <select class="w-1/4 px-3 py-2 border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]">
                <option>+91</option>
                <option>+1</option>
                <option>+44</option>
              </select>
              <input 
                type="tel" 
                id="phoneInput"
                placeholder="9876543210" 
                maxlength="10"
                class="flex-1 px-4 py-2 border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]"
              />
            </div>
            <p class="text-xs text-[#4c9a4c] mt-2">We'll send you a one-time password (OTP)</p>
          </div>
          <button 
            onclick="sendOTP()"
            class="w-full flex items-center justify-center overflow-hidden rounded-lg h-10 px-4 bg-[#13ec13] text-[#0d1b0d] text-sm font-bold leading-normal tracking-[0.015em] hover:bg-[#0dcc0d] transition"
          >
            <span class="truncate">Send OTP</span>
          </button>
        </div>

        <!-- OTP Step -->
        <div id="otpStep" class="space-y-4 hidden">
          <div>
            <label class="block text-sm font-medium text-[#0d1b0d] mb-2">Enter OTP</label>
            <p class="text-xs text-[#4c9a4c] mb-4">A 6-digit code has been sent to your phone</p>
            <div class="flex gap-2 justify-between">
              <input type="text" maxlength="1" class="otp-input border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]" onkeyup="moveToNext(this)"/>
              <input type="text" maxlength="1" class="otp-input border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]" onkeyup="moveToNext(this)"/>
              <input type="text" maxlength="1" class="otp-input border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]" onkeyup="moveToNext(this)"/>
              <input type="text" maxlength="1" class="otp-input border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]" onkeyup="moveToNext(this)"/>
              <input type="text" maxlength="1" class="otp-input border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]" onkeyup="moveToNext(this)"/>
              <input type="text" maxlength="1" class="otp-input border border-[#cfe7cf] rounded-lg focus:outline-none focus:ring-2 focus:ring-[#13ec13]" onkeyup="moveToNext(this)"/>
            </div>
          </div>
          <button 
            onclick="verifyOTP()"
            class="w-full flex items-center justify-center overflow-hidden rounded-lg h-10 px-4 bg-[#13ec13] text-[#0d1b0d] text-sm font-bold leading-normal tracking-[0.015em] hover:bg-[#0dcc0d] transition"
          >
            <span class="truncate">Verify & Login</span>
          </button>
          <button 
            onclick="goBackToPhone()"
            class="w-full text-center text-[#4c9a4c] text-sm font-medium hover:text-[#0d1b0d] transition"
          >
            Change Phone Number
          </button>
        </div>

        <p class="text-center text-xs text-[#4c9a4c] mt-6">
          By logging in, you agree to our <a href="#" class="underline">Terms of Service</a> and <a href="#" class="underline">Privacy Policy</a>
        </p>
      </div>
    </div>

    <div class="relative flex h-auto min-h-screen w-full flex-col bg-[#f8fcf8] group/design-root overflow-x-hidden" style='font-family: Lexend, "Noto Sans", sans-serif;'>
      <div class="layout-container flex h-full grow flex-col">
        <header class="flex items-center justify-between whitespace-nowrap border-b border-solid border-b-[#e7f3e7] px-10 py-3">
          <div class="flex items-center gap-4 text-[#0d1b0d]">
            <div class="size-4">
              <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path
                  d="M24 4C25.7818 14.2173 33.7827 22.2182 44 24C33.7827 25.7818 25.7818 33.7827 24 44C22.2182 33.7827 14.2173 25.7818 4 24C14.2173 22.2182 22.2182 14.2173 24 4Z"
                  fill="currentColor"
                ></path>
              </svg>
            </div>
            <h2 class="text-[#0d1b0d] text-lg font-bold leading-tight tracking-[-0.015em]">Krushi Mitra</h2>
          </div>
          <div class="flex flex-1 justify-end gap-8">
            <div class="flex items-center gap-9">
              <a class="text-[#0d1b0d] text-sm font-medium leading-normal hover:text-[#13ec13] transition" href="#home">Home</a>
              <a class="text-[#0d1b0d] text-sm font-medium leading-normal hover:text-[#13ec13] transition" href="#features">Features</a>
              <a class="text-[#0d1b0d] text-sm font-medium leading-normal hover:text-[#13ec13] transition" href="#pricing">Pricing</a>
              <a class="text-[#0d1b0d] text-sm font-medium leading-normal hover:text-[#13ec13] transition" href="#contact">Contact</a>
            </div>
            <button
              onclick="openAdminPanel()"
              class="flex min-w-[84px] max-w-[480px] cursor-pointer items-center justify-center overflow-hidden rounded-lg h-10 px-4 bg-[#13ec13] text-[#0d1b0d] text-sm font-bold leading-normal tracking-[0.015em] hover:bg-[#0dcc0d] transition"
            >
              <span class="truncate">Admin</span>
            </button>
          </div>
        </header>
        
        <!-- Hero Section -->
        <div id="home" class="hero-bg flex-1 flex items-center justify-center py-20">
          <div class="max-w-6xl mx-auto px-10 grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <!-- Left Content -->
            <div class="flex flex-col gap-6">
              <div class="flex items-center gap-2 bg-[#e7f3e7] w-fit px-4 py-2 rounded-full">
                <div class="size-2 bg-[#13ec13] rounded-full"></div>
                <span class="text-sm font-medium text-[#0d1b0d]">AI-Powered Agriculture</span>
              </div>
              <h1 class="text-5xl md:text-6xl font-bold text-[#0d1b0d] leading-tight">Grow Smarter with Krushi Mitra</h1>
              <p class="text-lg text-[#4c9a4c] leading-relaxed">
                Get personalized farming recommendations powered by AI. From crop guidance to market insights, Krushi Mitra helps you maximize your harvest and profits.
              </p>
              <div class="flex gap-4">
                <button
                  onclick="openAdminPanel()"
                  class="flex items-center justify-center px-8 py-3 bg-[#13ec13] text-[#0d1b0d] rounded-lg font-bold hover:bg-[#0dcc0d] transition"
                >
                  ADMIN
                </button>
                <button
                  onclick="document.getElementById('features').scrollIntoView({behavior: 'smooth'})"
                  class="flex items-center justify-center px-8 py-3 border-2 border-[#13ec13] text-[#0d1b0d] rounded-lg font-bold hover:bg-[#e7f3e7] transition"
                >
                  Learn More
                </button>
              </div>
              <div class="flex items-center gap-6 pt-4">
                <div class="border-t-2 border-[#13ec13] flex-1"></div>
                <p class="text-sm text-[#4c9a4c]">Trusted by <span class="font-bold">10,000+</span> farmers</p>
                <div class="border-t-2 border-[#13ec13] flex-1"></div>
              </div>
            </div>
            
            <!-- Right Image -->
            <div class="rounded-lg overflow-hidden border-2 border-[#cfe7cf] hover:border-[#13ec13] transition">
              <img src="main1.png" alt="Farm Scene" class="w-full h-auto object-cover"/>
            </div>
          </div>
        </div>

        
        <div id="features" class="px-10 py-20 bg-white">
          <div class="max-w-6xl mx-auto">
            <div class="text-center mb-16">
              <h2 class="text-4xl font-bold text-[#0d1b0d] mb-4">Why Farmers Choose Krushi Mitra</h2>
              <p class="text-lg text-[#4c9a4c]">Powerful features designed for modern farming</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
              <!-- Feature 1 -->
              <div class="feature-card flex flex-col gap-4 p-6 rounded-lg border border-[#cfe7cf]" onclick="makeCardGlow(this)">
                <div class="size-12 bg-[#e7f3e7] rounded-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" fill="#13ec13" viewBox="0 0 256 256">
                    <path d="M128,24A104,104,0,1,0,232,128,104.11,104.11,0,0,0,128,24Zm0,192a88,88,0,1,1,88-88A88.1,88.1,0,0,1,128,216Zm54.05-120.76a8,8,0,1,1-11.31,11.31L128,107.31,85.26,150.05a8,8,0,0,1-11.31-11.31L116.69,96,74,53.26a8,8,0,0,1,11.31-11.31L128,84.69l42.74-42.74a8,8,0,0,1,11.31,11.31L139.31,96Z"/>
                  </svg>
                </div>
                <h3 class="text-xl font-bold text-[#0d1b0d]">24/7 AI Assistant</h3>
                <p class="text-[#4c9a4c]">Get instant answers to your farming questions anytime, anywhere. Our AI learns from agricultural experts.</p>
              </div>

              <!-- Feature 2 -->
              <div class="feature-card flex flex-col gap-4 p-6 rounded-lg border border-[#cfe7cf]" onclick="makeCardGlow(this)">
                <div class="size-12 bg-[#e7f3e7] rounded-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" fill="#13ec13" viewBox="0 0 256 256">
                    <path d="M208,32H48A16,16,0,0,0,32,48V208a16,16,0,0,0,16,16H208a16,16,0,0,0,16-16V48A16,16,0,0,0,208,32Zm0,176H48V48H208V208Zm-32-80a8,8,0,0,1-8,8H136v40a8,8,0,0,1-16,0V136H88a8,8,0,0,1,0-16h40V80a8,8,0,0,1,16,0v40h40A8,8,0,0,1,176,128Z"/>
                  </svg>
                </div>
                <h3 class="text-xl font-bold text-[#0d1b0d]">Real-time Updates</h3>
                <p class="text-[#4c9a4c]">Weather forecasts, market prices, and crop health alerts delivered instantly to your phone via SMS & app.</p>
              </div>

              <!-- Feature 3 -->
              <div class="feature-card flex flex-col gap-4 p-6 rounded-lg border border-[#cfe7cf]" onclick="makeCardGlow(this)">
                <div class="size-12 bg-[#e7f3e7] rounded-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" fill="#13ec13" viewBox="0 0 256 256">
                    <path d="M100,156a28,28,0,1,1,28-28A28,28,0,0,1,100,156Zm0-48a20,20,0,1,0,20,20A20,20,0,0,0,100,108Zm29.66,66.34a8,8,0,0,1,0,11.31l-16,16a8,8,0,0,1-11.32,0l-44-44a8,8,0,0,1,11.32-11.31l38.34,38.34,10.34-10.34A8,8,0,0,1,129.66,174.34Zm39-134.63a104,104,0,0,0-151.08,142.18,8,8,0,0,0,12.24,10.36A88,88,0,1,1,40,128a8,8,0,0,0-16,0,104,104,0,0,0,144.66,102.63,8,8,0,1,0-12.24-10.36A88,88,0,1,1,216,128a8,8,0,0,0,16,0A104,104,0,0,0,169.66,39.71Z"/>
                  </svg>
                </div>
                <h3 class="text-xl font-bold text-[#0d1b0d]">Crop Disease Detection</h3>
                <p class="text-[#4c9a4c]">Upload photos of your crops and get instant diagnosis of diseases with recommended treatments.</p>
              </div>

              <!-- Feature 4 -->
              <div class="feature-card flex flex-col gap-4 p-6 rounded-lg border border-[#cfe7cf]" onclick="makeCardGlow(this)">
                <div class="size-12 bg-[#e7f3e7] rounded-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" fill="#13ec13" viewBox="0 0 256 256">
                    <path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"/>
                  </svg>
                </div>
                <h3 class="text-xl font-bold text-[#0d1b0d]">Market Intelligence</h3>
                <p class="text-[#4c9a4c]">Access current market prices, demand trends, and predictions to sell your produce at the best rates.</p>
              </div>

              <!-- Feature 5 -->
              <div class="feature-card flex flex-col gap-4 p-6 rounded-lg border border-[#cfe7cf]" onclick="makeCardGlow(this)">
                <div class="size-12 bg-[#e7f3e7] rounded-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" fill="#13ec13" viewBox="0 0 256 256">
                    <path d="M256,136a8,8,0,0,1-8,8H232v16a8,8,0,0,1-16,0V144H192a8,8,0,0,1,0-16h24V108a8,8,0,0,1,16,0v16h16A8,8,0,0,1,256,136ZM140,224a60,60,0,1,1,60-60A60.07,60.07,0,0,1,140,224Zm0-104a44,44,0,1,0,44,44A44.05,44.05,0,0,0,140,120ZM80,188a28,28,0,1,1,28-28A28,28,0,0,1,80,188Zm0-48a20,20,0,1,0,20,20A20,20,0,0,0,80,140ZM60,88A36,36,0,1,1,96,52,36,36,0,0,1,60,88Zm16,0a20,20,0,1,0,20-20A20,20,0,0,0,76,88Z"/>
                  </svg>
                </div>
                <h3 class="text-xl font-bold text-[#0d1b0d]">Multi-Community Network</h3>
                <p class="text-[#4c9a4c]">Connect with other farmers, share experiences, and learn best practices from your community.</p>
              </div>

              <!-- Feature 6 -->
              <div class="feature-card flex flex-col gap-4 p-6 rounded-lg border border-[#cfe7cf]" onclick="makeCardGlow(this)">
                <div class="size-12 bg-[#e7f3e7] rounded-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24px" height="24px" fill="#13ec13" viewBox="0 0 256 256">
                    <path d="M128,24A104,104,0,1,0,232,128,104.11,104.11,0,0,0,128,24Zm0,192a88,88,0,1,1,88-88A88.1,88.1,0,0,1,128,216Zm44-88a8,8,0,0,1-8,8H128a8,8,0,0,1-8-8V64a8,8,0,0,1,16,0v72h36A8,8,0,0,1,172,128Z"/>
                  </svg>
                </div>
                <h3 class="text-xl font-bold text-[#0d1b0d]">Farming Calendar</h3>
                <p class="text-[#4c9a4c]">Personalized seasonal planning with reminders for sowing, planting, fertilizing, and harvesting.</p>
              </div>
            </div>
          </div>
        </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
              <!-- Row 1 -->  
          </div>
        </div>

        <div id="pricing" class="px-40 flex flex-1 justify-center py-5">
          <div class="layout-content-container flex flex-col max-w-[960px] flex-1">
            <div class="flex flex-wrap justify-between gap-3 p-4">
              <div class="flex min-w-72 flex-col gap-3">
                <p class="text-[#0d1b0d] tracking-light text-[32px] font-bold leading-tight">Plans for Farmers</p>
                <p class="text-[#4c9a4c] text-sm font-normal leading-normal">
                  Two simple plans to suit your farming needs. Upgrade anytime.
                </p>
              </div>
            </div>
            <h2 class="text-[#0d1b0d] text-[22px] font-bold leading-tight tracking-[-0.015em] px-4 pb-3 pt-5">Choose Your Plan</h2>
            <div class="grid grid-cols-[repeat(auto-fit,minmax(280px,1fr))] gap-6 px-4 py-3">
              <!-- Simple Plan -->
              <div class="flex flex-1 flex-col gap-4 rounded-lg border border-solid border-[#cfe7cf] bg-[#f8fcf8] p-6">
                <div class="flex flex-col gap-1">
                  <h1 class="text-[#0d1b0d] text-base font-bold leading-tight">Free Forever</h1>
                  <p class="flex items-baseline gap-1 text-[#0d1b0d]">
                    <span class="text-[#0d1b0d] text-4xl font-black leading-tight tracking-[-0.033em]">₹0</span>
                    <span class="text-[#0d1b0d] text-base font-bold leading-tight">/month</span>
                  </p>
                </div>
                <button onclick="openAdminPanel()" class="flex min-w-[84px] max-w-[480px] cursor-pointer items-center justify-center overflow-hidden rounded-lg h-10 px-4 bg-[#13ec13] text-[#0d1b0d] text-sm font-bold leading-normal tracking-[0.015em] hover:bg-[#0dcc0d] transition">
                  <span class="truncate">Get Started</span>
                </button>
                <div class="flex flex-col gap-2">
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Basic AI farming assistant
                  </div>
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Weather updates
                  </div>
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Community support
                  </div>
                </div>
              </div>
              
              <!-- Premium Plan -->
              <div class="flex flex-1 flex-col gap-4 rounded-lg border-2 border-[#13ec13] bg-[#f8fcf8] p-6 shadow-lg">
                <div class="flex flex-col gap-1">
                  <div class="flex items-center justify-between">
                    <h1 class="text-[#0d1b0d] text-base font-bold leading-tight">Premium</h1>
                    <p class="text-[#0d1b0d] text-xs font-medium leading-normal tracking-[0.015em] rounded-lg bg-[#13ec13] px-3 py-[3px] text-center">Popular</p>
                  </div>
                  <p class="flex items-baseline gap-1 text-[#0d1b0d]">
                    <span class="text-[#0d1b0d] text-4xl font-black leading-tight tracking-[-0.033em]">₹499</span>
                    <span class="text-[#0d1b0d] text-base font-bold leading-tight">/month</span>
                  </p>
                </div>
                <button onclick="openAdminPanel()" class="flex min-w-[84px] max-w-[480px] cursor-pointer items-center justify-center overflow-hidden rounded-lg h-10 px-4 bg-[#13ec13] text-[#0d1b0d] text-sm font-bold leading-normal tracking-[0.015em] hover:bg-[#0dcc0d] transition">
                  <span class="truncate">Upgrade Now</span>
                </button>
                <div class="flex flex-col gap-2">
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Advanced AI farming assistant
                  </div>
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Market price updates
                  </div>
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Crop disease detection
                  </div>
                  <div class="text-[13px] font-normal leading-normal flex gap-3 text-[#0d1b0d]">
                    <div class="text-[#13ec13]">✓</div>
                    Priority support
                  </div>
                </div>
              </div>
            </div>
            
            <!-- Contact Section -->
            <div class="px-4 py-8 mt-8">
              <div class="flex flex-col gap-6 rounded-lg border-2 border-[#cfe7cf] bg-gradient-to-br from-[#f8fcf8] to-[#e7f3e7] p-8 max-w-md mx-auto">
                <div class="flex flex-col gap-2">
                  <h2 class="text-[#0d1b0d] text-2xl font-bold">Contact Us</h2>
                  <p class="text-[#4c9a4c] text-sm">Have questions? Contact us for support</p>
                </div>
                <div class="flex flex-col gap-4">
                  <div class="flex items-center gap-3">
                    <div class="text-[#13ec13] text-2xl"></div>
                    <div>
                      <p class="text-[#0d1b0d] text-sm font-bold">Email</p>
                      <p class="text-[#4c9a4c] text-sm">sachinmpoojarya@gmail.com</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="text-[#13ec13] text-2xl"></div>
                    <div>
                      <p class="text-[#0d1b0d] text-sm font-bold">Phone</p>
                      <p class="text-[#4c9a4c] text-sm">+91 8792047732 </p>
                    </div>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="text-[#13ec13] text-2xl"></div>
                    <div>
                      <p class="text-[#0d1b0d] text-sm font-bold">WhatsApp</p>
                      <p class="text-[#4c9a4c] text-sm">+91 9876543210</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
            <!-- Features Box -->
            <div class="px-4 py-10 mt-10">
              <div class="flex flex-col gap-6 rounded-lg border-2 border-[#13ec13] bg-[#f8fcf8] p-8">
                <div class="flex flex-col gap-2 text-center">
                  <h2 class="text-[#0d1b0d] text-3xl font-bold">What Krushi Mitra Offers</h2>
                  <p class="text-[#4c9a4c] text-sm">Complete AI-powered farming solutions for modern farmers</p>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                  <!-- Feature 1 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Detects sugarcane diseases</p>
                  </div>
                  <!-- Feature 2 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Suggests relevant YouTube videos</p>
                  </div>
                  <!-- Feature 3 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Identifies pest attacks</p>
                  </div>
                  <!-- Feature 4 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Recommends pest control videos</p>
                  </div>
                  <!-- Feature 5 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Suggests fertilizer guidance videos</p>
                  </div>
                  <!-- Feature 6 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Provides irrigation videos</p>
                  </div>
                  <!-- Feature 7 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Predicts lodging risk</p>
                  </div>
                  <!-- Feature 8 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Suggests prevention technique videos</p>
                  </div>
                  <!-- Feature 9 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Estimates crop yield</p>
                  </div>
                  <!-- Feature 10 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Shares yield improvement videos</p>
                  </div>
                  <!-- Feature 11 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Detects nutrient deficiency</p>
                  </div>
                  <!-- Feature 12 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Recommends nutrient management videos</p>
                  </div>
                  <!-- Feature 13 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Identifies weed problems</p>
                  </div>
                  <!-- Feature 14 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Suggests weed control videos</p>
                  </div>
                  <!-- Feature 15 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Monitors crop health</p>
                  </div>
                  <!-- Feature 16 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Shares crop diagnosis videos</p>
                  </div>
                  <!-- Feature 17 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Shows applicable government schemes</p>
                  </div>
                  <!-- Feature 18 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Displays online pesticide platforms</p>
                  </div>
                  <!-- Feature 19 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Supports multilingual interaction</p>
                  </div>
                  <!-- Feature 20 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Validates fertilizer and pesticide bills</p>
                  </div>
                  <!-- Feature 21 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Accepts image inputs</p>
                  </div>
                  <!-- Feature 22 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Accepts text inputs</p>
                  </div>
                  <!-- Feature 23 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Accepts voice inputs</p>
                  </div>
                  <!-- Feature 24 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Provides crop advisory in local language</p>
                  </div>
                  <!-- Feature 25 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Answers farmer questions</p>
                  </div>
                  <!-- Feature 26 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Sends weather alert notifications</p>
                  </div>
                  <!-- Feature 27 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Provides voice-based guidance</p>
                  </div>
                  <!-- Feature 28 -->
                  <div class="flex items-center gap-3 p-3 rounded-lg bg-white border border-[#e7f3e7] hover:border-[#13ec13] transition">
                    <div class="text-[#13ec13] text-xl flex-shrink-0">✓</div>
                    <p class="text-[#0d1b0d] text-sm font-medium">Supports offline advisory via SMS</p>
                  </div>
                </div>
              </div>
            </div>
            
            <h2 class="text-[#0d1b0d] text-[22px] font-bold leading-tight tracking-[-0.015em] px-4 pb-3 pt-5">Frequently Asked Questions</h2>
            <div class="flex flex-col p-4 gap-3">
              <details class="flex flex-col rounded-lg border border-[#cfe7cf] bg-[#f8fcf8] px-[15px] py-[7px] group" open="">
                <summary class="flex cursor-pointer items-center justify-between gap-6 py-2">
                  <p class="text-[#0d1b0d] text-sm font-medium leading-normal">How is my data protected?</p>
                  <div class="text-[#0d1b0d] group-open:rotate-180" data-icon="CaretDown" data-size="20px" data-weight="regular">
                    <svg xmlns="http://www.w3.org/2000/svg" width="20px" height="20px" fill="currentColor" viewBox="0 0 256 256">
                      <path d="M213.66,101.66l-80,80a8,8,0,0,1-11.32,0l-80-80A8,8,0,0,1,53.66,90.34L128,164.69l74.34-74.35a8,8,0,0,1,11.32,11.32Z"></path>
                    </svg>
                  </div>
                </summary>
                <!-- <p class="text-[#4c9a4c] text-sm font-normal leading-normal pb-2">
                  We take your privacy seriously. All data is encrypted and stored securely. We do not share your personal information with third parties without your consent.
                </p> -->
              </details>
              <details class="flex flex-col rounded-lg border border-[#cfe7cf] bg-[#f8fcf8] px-[15px] py-[7px] group">
                <summary class="flex cursor-pointer items-center justify-between gap-6 py-2">
                  <p class="text-[#0d1b0d] text-sm font-medium leading-normal">What payment methods are available?</p>
                  <div class="text-[#0d1b0d] group-open:rotate-180" data-icon="CaretDown" data-size="20px" data-weight="regular">
                    <svg xmlns="http://www.w3.org/2000/svg" width="20px" height="20px" fill="currentColor" viewBox="0 0 256 256">
                      <path d="M213.66,101.66l-80,80a8,8,0,0,1-11.32,0l-80-80A8,8,0,0,1,53.66,90.34L128,164.69l74.34-74.35a8,8,0,0,1,11.32,11.32Z"></path>
                    </svg>
                  </div>
                </summary>
                <!-- <p class="text-[#4c9a4c] text-sm font-normal leading-normal pb-2">
                  We take your privacy seriously. All data is encrypted and stored securely. We do not share your personal information with third parties without your consent.
                </p> -->
              </details>
              <details class="flex flex-col rounded-lg border border-[#cfe7cf] bg-[#f8fcf8] px-[15px] py-[7px] group">
                <summary class="flex cursor-pointer items-center justify-between gap-6 py-2">
                  <p class="text-[#0d1b0d] text-sm font-medium leading-normal">Can I switch plans later?</p>
                  <div class="text-[#0d1b0d] group-open:rotate-180" data-icon="CaretDown" data-size="20px" data-weight="regular">
                    <svg xmlns="http://www.w3.org/2000/svg" width="20px" height="20px" fill="currentColor" viewBox="0 0 256 256">
                      <path d="M213.66,101.66l-80,80a8,8,0,0,1-11.32,0l-80-80A8,8,0,0,1,53.66,90.34L128,164.69l74.34-74.35a8,8,0,0,1,11.32,11.32Z"></path>
                    </svg>
                  </div>
                </summary>
                <!-- <p class="text-[#4c9a4c] text-sm font-normal leading-normal pb-2">
                  We take your privacy seriously. All data is encrypted and stored securely. We do not share your personal information with third parties without your consent.
                </p> -->
              </details>
            </div>
            <!-- <p class="text-[#0d1b0d] text-base font-normal leading-normal pb-3 pt-1 px-4 text-center">
              For payment, we support local methods like UPI and Mobile Money. Contact us for more details.
            </p> -->
          </div>
        </div>
        <footer class="flex justify-center">
          <div class="flex max-w-[960px] flex-1 flex-col">
            <footer class="flex flex-col gap-6 px-5 py-10 text-center @container">
              <div class="flex flex-wrap items-center justify-center gap-6 @[480px]:flex-row @[480px]:justify-around">
                <a class="text-[#4c9a4c] text-base font-normal leading-normal min-w-40" href="#">Home</a>
                <a class="text-[#4c9a4c] text-base font-normal leading-normal min-w-40" href="#">Features</a>
                <a class="text-[#4c9a4c] text-base font-normal leading-normal min-w-40" href="#">Pricing</a>
                <a class="text-[#4c9a4c] text-base font-normal leading-normal min-w-40" href="#">Contact</a>
                <a class="text-[#4c9a4c] text-base font-normal leading-normal min-w-40" href="#">Privacy Policy</a>
                <a class="text-[#4c9a4c] text-base font-normal leading-normal min-w-40" href="#">Terms of Service</a>
              </div>
              <p class="text-[#4c9a4c] text-base font-normal leading-normal">@2026 Krushi Mitra. All rights reserved.</p>
            </footer>
          </div>
        </footer>
      </div>
    </div>

    <script>
      // Initialize date and time on page load
      document.addEventListener('DOMContentLoaded', function() {
        updateDateTime();
        setInterval(updateDateTime, 1000);
      });

      function updateDateTime() {
        const now = new Date();
        const options = { year: 'numeric', month: 'long', day: 'numeric' };
        const dateStr = now.toLocaleDateString('en-IN', options);
        const timeStr = now.toLocaleTimeString('en-IN');
        
        const dateEl = document.getElementById('currentDate');
        const timeEl = document.getElementById('currentTime');
        const dashDateEl = document.getElementById('dashDate');
        const dashTimeEl = document.getElementById('dashTime');
        
        if (dateEl) dateEl.textContent = dateStr;
        if (timeEl) timeEl.textContent = timeStr;
        if (dashDateEl) dashDateEl.textContent = dateStr;
        if (dashTimeEl) dashTimeEl.textContent = timeStr;
      }

      function openAdminPanel() {
        document.getElementById('adminLoginModal').classList.remove('hidden');
        document.getElementById('adminLoginModal').classList.add('flex');
      }

      function closeAdminPanel() {
        document.getElementById('adminPanel').classList.add('hidden');
        document.getElementById('adminPanel').classList.remove('flex');
      }

      function closeAdminLogin() {
        document.getElementById('adminLoginModal').classList.add('hidden');
        document.getElementById('adminLoginModal').classList.remove('flex');
      }

      function verifyAdminLogin() {
        const adminId = document.getElementById('adminIdInput').value;
        const password = document.getElementById('adminPasswordInput').value;

        // Credentials validation
        if (adminId === 'admin123' && password === 'password123') {
          // Close login and open dashboard
          closeAdminLogin();
          document.getElementById('adminPanel').classList.remove('hidden');
          document.getElementById('adminPanel').classList.add('flex');
          updateDateTime();
          
          // Clear inputs
          document.getElementById('adminIdInput').value = '';
          document.getElementById('adminPasswordInput').value = '';
        } else {
          alert('Invalid Admin ID or Password!\n\nDefault Credentials:\nAdmin ID: admin123\nPassword: password123');
        }
      }

      function openLoginModal() {
        document.getElementById('loginModal').classList.remove('hidden');
        document.getElementById('loginModal').classList.add('flex');
        document.getElementById('phoneStep').classList.remove('hidden');
        document.getElementById('otpStep').classList.add('hidden');
      }

      function closeLoginModal() {
        document.getElementById('loginModal').classList.add('hidden');
        document.getElementById('loginModal').classList.remove('flex');
      }

      function sendOTP() {
        const phone = document.getElementById('phoneInput').value;
        if (phone.length !== 10) {
          alert('Please enter a valid 10-digit phone number');
          return;
        }
        // Show OTP step
        document.getElementById('phoneStep').classList.add('hidden');
        document.getElementById('otpStep').classList.remove('hidden');
        // Clear previous OTP inputs
        document.querySelectorAll('.otp-input').forEach(input => input.value = '');
        alert('OTP sent to +91' + phone + '! (Demo mode - use any 6 digits)');
      }

      function moveToNext(element) {
        if (element.value.length === 1) {
          const inputs = document.querySelectorAll('.otp-input');
          const currentIndex = Array.from(inputs).indexOf(element);
          if (currentIndex < inputs.length - 1) {
            inputs[currentIndex + 1].focus();
          }
        }
      }

      function verifyOTP() {
        const otpInputs = document.querySelectorAll('.otp-input');
        const otp = Array.from(otpInputs).map(input => input.value).join('');
        
        if (otp.length !== 6) {
          alert('Please enter all 6 digits');
          return;
        }

        // Simulate successful login
        alert('Login successful! Welcome to Krushi Mitra.');
        closeLoginModal();
        document.getElementById('phoneInput').value = '';
        document.querySelectorAll('.otp-input').forEach(input => input.value = '');
      }

      function goBackToPhone() {
        document.getElementById('phoneStep').classList.remove('hidden');
        document.getElementById('otpStep').classList.add('hidden');
      }

      // Close modal when clicking outside
      document.getElementById('loginModal').addEventListener('click', function(e) {
        if (e.target === this) {
          closeLoginModal();
        }
      });

      // Close admin login when clicking outside
      document.getElementById('adminLoginModal').addEventListener('click', function(e) {
        if (e.target === this) {
          closeAdminLogin();
        }
      });

      // Close admin panel when clicking outside
      document.getElementById('adminPanel').addEventListener('click', function(e) {
        if (e.target === this) {
          closeAdminPanel();
        }
      });

      // Allow Enter key to submit admin login
      document.addEventListener('DOMContentLoaded', function() {
        const adminIdInput = document.getElementById('adminIdInput');
        const adminPasswordInput = document.getElementById('adminPasswordInput');
        
        if (adminPasswordInput) {
          adminPasswordInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
              verifyAdminLogin();
            }
          });
        }
      });

      function makeCardGlow(element) {
        // Remove glow from all cards
        document.querySelectorAll('.feature-card').forEach(card => {
          card.classList.remove('glow');
        });
        
        // Add glow to clicked card
        element.classList.add('glow');
        
        // Remove glow after animation completes
        setTimeout(() => {
          element.classList.remove('glow');
        }, 800);
      }
    </script>
  </body>
</html>
