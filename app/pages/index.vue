<template>
  <div class="min-h-screen">
    <!-- Header -->
    <AppHeader />

    <!-- Hero Section -->
    <section
      id="home"
      class="relative min-h-screen bg-gradient-to-br from-purple-50 via-blue-50 to-indigo-100 flex items-center justify-center pt-20"
    >
      <!-- Background Image -->
      <div class="absolute inset-0 z-0">
        <img
          src="/assets/img/home_banner.png"
          alt="Background"
          class="w-full h-full object-cover opacity-30"
        />
      </div>

      <div class="relative z-10 max-w-7xl mx-auto px-6 text-center">
        <div class="max-w-4xl mx-auto">
          <h1
            class="text-5xl md:text-7xl font-bold text-gray-900 mb-6 leading-tight"
          >
            AI-Powered Accounting for Global
            <span class="text-primary-500">Businesses</span>
          </h1>

          <p
            class="text-xl md:text-2xl text-gray-600 mb-8 max-w-3xl mx-auto leading-relaxed"
          >
            Streamline your accounting processes with our intelligent AI
            solutions. Designed for modern businesses that need accuracy,
            efficiency, and global compliance.
          </p>

          <div
            class="flex flex-col sm:flex-row gap-4 justify-center items-center mb-12"
          >
            <UButton
              color="primary"
              variant="solid"
              size="xl"
              class="px-8 py-4 text-lg font-semibold"
            >
              Get Started
            </UButton>
            <UButton
              color="gray"
              variant="outline"
              size="xl"
              class="px-8 py-4 text-lg font-semibold"
            >
              Watch Demo
            </UButton>
          </div>
        </div>

        <!-- Dashboard Preview -->
        <div class="max-w-6xl mx-auto mt-16">
          <div
            class="bg-white rounded-2xl shadow-2xl border border-gray-200/50 overflow-hidden"
          >
            <div class="bg-gray-50 px-6 py-4 border-b border-gray-200">
              <div class="flex items-center space-x-2">
                <div class="w-3 h-3 bg-red-400 rounded-full" />
                <div class="w-3 h-3 bg-yellow-400 rounded-full" />
                <div class="w-3 h-3 bg-green-400 rounded-full" />
              </div>
            </div>
            <div class="p-8">
              <!-- Dashboard Content Placeholder -->
              <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                <div
                  class="bg-gradient-to-r from-blue-500 to-blue-600 rounded-lg p-6 text-white"
                >
                  <div class="text-sm opacity-80 mb-2">Total Revenue</div>
                  <div class="text-3xl font-bold">$45.2K</div>
                </div>
                <div
                  class="bg-gradient-to-r from-green-500 to-green-600 rounded-lg p-6 text-white"
                >
                  <div class="text-sm opacity-80 mb-2">Expenses</div>
                  <div class="text-3xl font-bold">$12.8K</div>
                </div>
                <div
                  class="bg-gradient-to-r from-purple-500 to-purple-600 rounded-lg p-6 text-white"
                >
                  <div class="text-sm opacity-80 mb-2">Net Profit</div>
                  <div class="text-3xl font-bold">$32.4K</div>
                </div>
              </div>

              <!-- Table Preview -->
              <div class="bg-gray-50 rounded-lg p-6">
                <div
                  class="grid grid-cols-4 gap-4 text-sm font-medium text-gray-600 mb-4"
                >
                  <div>Transaction</div>
                  <div>Date</div>
                  <div>Category</div>
                  <div>Amount</div>
                </div>
                <div class="space-y-3">
                  <div class="grid grid-cols-4 gap-4 text-sm">
                    <div>Office Supplies</div>
                    <div>Jan 15, 2024</div>
                    <div>Expenses</div>
                    <div class="text-red-600">-$245.00</div>
                  </div>
                  <div class="grid grid-cols-4 gap-4 text-sm">
                    <div>Client Payment</div>
                    <div>Jan 14, 2024</div>
                    <div>Revenue</div>
                    <div class="text-green-600">+$2,500.00</div>
                  </div>
                  <div class="grid grid-cols-4 gap-4 text-sm">
                    <div>Software License</div>
                    <div>Jan 13, 2024</div>
                    <div>Expenses</div>
                    <div class="text-red-600">-$99.00</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Features Section -->
    <section id="features" class="py-24 bg-white">
      <div class="max-w-7xl mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-6">
            Core Features
          </h2>
          <p class="text-xl text-gray-600 max-w-3xl mx-auto">
            Powerful tools designed to streamline your accounting workflow and
            boost productivity
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- Smart Bank Scanner -->
          <div
            class="bg-gradient-to-br from-purple-50 to-purple-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-purple-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_ai.svg"
                alt="AI Scanner"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">
              Smart Bank Scanner
            </h3>
            <p class="text-gray-600 leading-relaxed">
              Automatically scan and categorize bank statements with our
              advanced AI technology for seamless data entry.
            </p>
          </div>

          <!-- AI Tax Advisor -->
          <div
            class="bg-gradient-to-br from-blue-50 to-blue-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-blue-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_tax.svg"
                alt="Tax Advisor"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">AI Tax Advisor</h3>
            <p class="text-gray-600 leading-relaxed">
              Get intelligent tax recommendations and ensure compliance with our
              AI-powered tax advisory system.
            </p>
          </div>

          <!-- Smart Payroll -->
          <div
            class="bg-gradient-to-br from-green-50 to-green-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-green-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_payroll.svg"
                alt="Payroll"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">Smart Payroll</h3>
            <p class="text-gray-600 leading-relaxed">
              Streamline payroll processing with automated calculations, tax
              deductions, and compliance management.
            </p>
          </div>

          <!-- CRA Collaboration -->
          <div
            class="bg-gradient-to-br from-orange-50 to-orange-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-orange-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_cra.svg"
                alt="CRA"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">
              CRA Collaboration
            </h3>
            <p class="text-gray-600 leading-relaxed">
              Direct integration with CRA systems for seamless tax filing and
              compliance reporting.
            </p>
          </div>

          <!-- CRM -->
          <div
            class="bg-gradient-to-br from-pink-50 to-pink-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-pink-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_crm.svg"
                alt="CRM"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">CRM</h3>
            <p class="text-gray-600 leading-relaxed">
              Manage client relationships with integrated CRM tools designed
              specifically for accounting firms.
            </p>
          </div>

          <!-- Inventory -->
          <div
            class="bg-gradient-to-br from-indigo-50 to-indigo-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-indigo-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_inventory.svg"
                alt="Inventory"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">Inventory</h3>
            <p class="text-gray-600 leading-relaxed">
              Track and manage inventory with real-time updates and automated
              valuation calculations.
            </p>
          </div>

          <!-- Mail -->
          <div
            class="bg-gradient-to-br from-teal-50 to-teal-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-teal-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_mail.svg"
                alt="Mail"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">Mail</h3>
            <p class="text-gray-600 leading-relaxed">
              Integrated email system for seamless communication with clients
              and automated document sharing.
            </p>
          </div>

          <!-- OA (Office Automation) -->
          <div
            class="bg-gradient-to-br from-yellow-50 to-yellow-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-yellow-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_oa.svg"
                alt="Office Automation"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">OA</h3>
            <p class="text-gray-600 leading-relaxed">
              Comprehensive office automation tools to streamline workflows and
              improve team productivity.
            </p>
          </div>

          <!-- AI Native Accounting -->
          <div
            class="bg-gradient-to-br from-purple-50 to-purple-100 rounded-2xl p-8 text-center"
          >
            <div
              class="w-16 h-16 bg-purple-500 rounded-2xl flex items-center justify-center mx-auto mb-6"
            >
              <img
                src="/assets/img/feature_ai_native.svg"
                alt="AI Native"
                class="w-8 h-8"
              />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-4">
              AI Native Accounting
            </h3>
            <p class="text-gray-600 leading-relaxed">
              Experience the future of accounting with our AI-native platform
              that learns and adapts to your business.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Built for Global Business Needs Section -->
    <section id="business" class="py-24 bg-gray-50">
      <div class="max-w-7xl mx-auto px-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-8">
              Built for Global Business Needs
            </h2>

            <div class="space-y-6">
              <div class="flex items-start space-x-4">
                <div class="flex-shrink-0">
                  <img
                    src="/assets/img/Check-one.svg"
                    alt="Check"
                    class="w-6 h-6 mt-1"
                  />
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-2">
                    24/7 Compliance Monitoring
                  </h3>
                  <p class="text-gray-600">
                    Stay compliant across multiple jurisdictions with our
                    automated monitoring system that tracks regulatory changes
                    in real-time.
                  </p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="flex-shrink-0">
                  <img
                    src="/assets/img/Check-one.svg"
                    alt="Check"
                    class="w-6 h-6 mt-1"
                  />
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-2">
                    Multi-Language Support
                  </h3>
                  <p class="text-gray-600">
                    Operate seamlessly across different markets with support for
                    multiple languages and local accounting standards.
                  </p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="flex-shrink-0">
                  <img
                    src="/assets/img/Check-one.svg"
                    alt="Check"
                    class="w-6 h-6 mt-1"
                  />
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-2">
                    Bank Integration
                  </h3>
                  <p class="text-gray-600">
                    Connect with over 10,000 banks worldwide for automatic
                    transaction import and reconciliation.
                  </p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="flex-shrink-0">
                  <img
                    src="/assets/img/Check-one.svg"
                    alt="Check"
                    class="w-6 h-6 mt-1"
                  />
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-2">
                    API-First Design
                  </h3>
                  <p class="text-gray-600">
                    Integrate seamlessly with your existing business tools
                    through our comprehensive API ecosystem.
                  </p>
                </div>
              </div>
            </div>

            <!-- Stats -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8 mt-12">
              <div class="text-center">
                <div class="text-3xl font-bold text-primary-500 mb-2">
                  10,000+
                </div>
                <div class="text-sm text-gray-600">Happy Customers</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-bold text-primary-500 mb-2">
                  $50L+
                </div>
                <div class="text-sm text-gray-600">Transactions Processed</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-bold text-primary-500 mb-2">500+</div>
                <div class="text-sm text-gray-600">Integrations</div>
              </div>
              <div class="text-center">
                <div class="text-3xl font-bold text-primary-500 mb-2">100%</div>
                <div class="text-sm text-gray-600">Uptime</div>
              </div>
            </div>
          </div>

          <div class="relative">
            <!-- Person Image -->
            <div class="relative z-10">
              <img
                src="/assets/img/feature_person.png"
                alt="Business Person"
                class="w-full max-w-md mx-auto"
              />
            </div>

            <!-- Floating Elements -->
            <div
              class="absolute top-10 right-10 bg-white rounded-lg shadow-lg p-4 z-20"
            >
              <div class="flex items-center space-x-3">
                <div
                  class="w-8 h-8 bg-green-100 rounded-full flex items-center justify-center"
                >
                  <div class="w-3 h-3 bg-green-500 rounded-full" />
                </div>
                <div>
                  <div class="text-sm font-semibold">$45.2K</div>
                  <div class="text-xs text-gray-500">Monthly Revenue</div>
                </div>
              </div>
            </div>

            <!-- Bank Logos -->
            <div
              class="absolute bottom-10 left-10 bg-white rounded-lg shadow-lg p-4 z-20"
            >
              <div class="flex items-center space-x-2">
                <img
                  src="/assets/img/bank_td.png"
                  alt="TD Bank"
                  class="w-8 h-8"
                />
                <img src="/assets/img/bank_rbc.png" alt="RBC" class="w-8 h-8" />
                <img src="/assets/img/bank_bmo.png" alt="BMO" class="w-8 h-8" />
                <img
                  src="/assets/img/bank_scotia.png"
                  alt="Scotia"
                  class="w-8 h-8"
                />
                <img src="/assets/img/bank_nbc.png" alt="NBC" class="w-8 h-8" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Ready to Transform Your Accounting Section -->
    <section
      id="contact"
      class="py-24 bg-gradient-to-br from-gray-900 via-blue-900 to-purple-900 text-white"
    >
      <div class="max-w-4xl mx-auto px-6 text-center">
        <h2 class="text-4xl md:text-5xl font-bold mb-6">
          Ready to Transform Your Accounting?
        </h2>

        <p class="text-xl text-gray-300 mb-12 max-w-2xl mx-auto">
          Join thousands of businesses that have revolutionized their accounting
          processes with our AI-powered platform. Start your free trial today.
        </p>

        <div
          class="flex flex-col sm:flex-row gap-4 justify-center items-center mb-16"
        >
          <UButton
            color="primary"
            variant="solid"
            size="xl"
            class="px-8 py-4 text-lg font-semibold"
          >
            Start Free Trial
          </UButton>
          <UButton
            color="white"
            variant="outline"
            size="xl"
            class="px-8 py-4 text-lg font-semibold"
          >
            Schedule Demo
          </UButton>
        </div>

        <!-- Footer -->
        <div class="border-t border-gray-700 pt-8">
          <div class="flex flex-col md:flex-row justify-between items-center">
            <div class="flex items-center mb-4 md:mb-0">
              <img
                src="/assets/img/logo_footer.svg"
                alt="LARK AI"
                class="h-8 w-auto"
              />
            </div>

            <div class="text-sm text-gray-400">
              © 2024 LARK AI. All rights reserved. | Privacy Policy | Terms of
              Service
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
// SEO Meta
useHead({
  title: "LARK AI - AI-Powered Accounting for Global Businesses",
  meta: [
    {
      name: "description",
      content:
        "Streamline your accounting processes with our intelligent AI solutions. Designed for modern businesses that need accuracy, efficiency, and global compliance.",
    },
    { name: "viewport", content: "width=device-width, initial-scale=1" },
  ],
});
</script>
