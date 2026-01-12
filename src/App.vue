<template>
  <div class="app">
    <div v-if="showNotice" class="modal-mask">
      <div class="modal">
        <h2>Polymarket 刷交互提醒</h2>
        <p>本门户用于模拟刷交互与空投行为，请务必控制金额和风险。</p>
        <ul>
          <li>单笔金额尽量小，分批执行，避免异常波动。</li>
          <li>注意盘口深度，YES/NO 差距过大会产生磨损。</li>
          <li>提前卖出可能产生约 0.1% 磨损，尽量等待 redeem。</li>
          <li>多账户操作需注意资金归集与风控。</li>
        </ul>
        <div class="inline">
          <button @click="showNotice = false">我已知晓</button>
        </div>
      </div>
    </div>
    <aside class="sidebar">
      <div class="brand">Polymarket 刷交互门户</div>
      <div class="nav-list">
        <div
          v-for="tab in tabs"
          :key="tab.id"
          class="nav-item"
          :class="{ active: tab.id === activeTabId }"
          @click="activeTabId = tab.id"
        >
          <strong>{{ tab.title }}</strong>
          <small>{{ tab.subtitle }}</small>
        </div>
      </div>
    </aside>

    <section class="content">
      <header>
        <div class="header-actions">
          <div>
            <h1>{{ activeTab?.title }}</h1>
            <p>{{ activeTab?.description }}</p>
          </div>
          <button class="ghost" @click="showHedgeGuide = true">操作说明</button>
        </div>
      </header>

      <section class="grid" v-if="activeTabId === 'accounts'">
        <div class="card">
          <h3>账户批量管理</h3>
          <p>批量导入私钥，点击按钮加载交易量。</p>
          <div class="inline tight">
            <button @click="showImportModal = true">导入账户</button>
            <button class="ghost" @click="clearWallets">清空</button>
            <button class="ghost" @click="openRedeemModal">批量 Redeem</button>
            <button class="ghost" @click="loadVolumes">查询交易量</button>
            <div class="card-sub">已选 {{ selectedCount }} / {{ wallets.length }}</div>
          </div>
          <div class="table">
            <div class="table-row header">
              <div></div>
              <div>#</div>
              <div>地址</div>
              <div>余额</div>
              <div>账户 Vol</div>
              <div></div>
            </div>
            <div v-for="wallet in wallets" :key="wallet.id" class="table-row">
              <input type="checkbox" v-model="wallet.selected" />
              <div>{{ wallet.index }}</div>
              <div>{{ wallet.address }}</div>
              <div>{{ wallet.balance }}</div>
              <div>{{ showVolumes ? wallet.volume : "-" }}</div>
              <div></div>
            </div>
          </div>
        </div>
      </section>

      <section class="grid" v-if="activeTabId === 'hedge'">
        <div class="card">
          <h3>双数账户对刷</h3>
          <p>勾选账户后，成对执行 YES/NO 买入。</p>
          <div class="table">
            <div class="table-row header">
              <div></div>
              <div>#</div>
              <div>地址</div>
              <div>余额</div>
              <div></div>
            </div>
            <div v-for="wallet in wallets" :key="wallet.id" class="table-row">
              <input type="checkbox" v-model="wallet.selected" />
              <div>{{ wallet.index }}</div>
              <div>{{ wallet.address }}</div>
              <div>{{ wallet.balance }}</div>
              <div></div>
            </div>
          </div>
          <div class="hedge-row">
            <div class="hedge-left">
              <div class="inline tight">
                <input v-model="slug" placeholder="polymarket.com/event/..." />
                <button @click="loadMarket">加载市场</button>
              </div>
              <div v-if="market" class="callout">
                <strong>{{ market.title }}</strong>
                <div>Outcome: {{ market.outcomes.join(" vs ") }}</div>
                <div>结算时间: {{ market.settlementTime }}</div>
              </div>
              <div class="inline tight">
                <input v-model="price" placeholder="price" />
                <input v-model="size" placeholder="size" />
                <button @click="hedge">开始对刷</button>
              </div>
            </div>
            <div class="hedge-right">
              <h3>盘口深度 (mock)</h3>
              <p>加载市场后展示订单簿深度。</p>
              <div v-if="market">
                <div class="depth-row">
                  <div><strong>{{ market.outcomes[0] }}</strong> {{ market.depth.yes }}</div>
                  <div class="depth-bar"><span class="yes" :style="{ width: market.depth.yesPct + '%' }"></span></div>
                </div>
                <div class="depth-row">
                  <div><strong>{{ market.outcomes[1] }}</strong> {{ market.depth.no }}</div>
                  <div class="depth-bar"><span class="no" :style="{ width: market.depth.noPct + '%' }"></span></div>
                </div>
                <div>Bid {{ market.orderbook.yesBid }} / Ask {{ market.orderbook.yesAsk }}</div>
                <div>Bid {{ market.orderbook.noBid }} / Ask {{ market.orderbook.noAsk }}</div>
              </div>
              <div v-else>暂无市场数据。</div>
            </div>
          </div>
        </div>
      </section>


      <section class="card">
        <h3>执行日志</h3>
        <div class="log">{{ logs.join("\n") }}</div>
      </section>
    </section>
  </div>

  <div v-if="showImportModal" class="modal-mask" @click.self="showImportModal = false">
    <div class="modal">
      <h2>导入账户</h2>
      <p>请选择导入方式：手动粘贴私钥或导入 CSV 文件。</p>
      <div class="inline">
        <button class="ghost" @click="importMode = 'paste'">手动填写</button>
        <button class="ghost" @click="importMode = 'csv'">导入 CSV</button>
      </div>
      <div v-if="importMode === 'paste'" class="card">
        <textarea v-model="privateKeys" placeholder="一行一个私钥"></textarea>
        <div class="inline tight">
          <button @click="confirmImport">确认导入</button>
          <button class="ghost" @click="showImportModal = false">取消</button>
        </div>
      </div>
      <div v-else class="card">
        <input type="file" accept=".csv" @change="loadCsv" />
        <p>CSV 文件需包含私钥列（第一列）。</p>
        <div class="inline tight">
          <button class="ghost" @click="showImportModal = false">关闭</button>
        </div>
      </div>
    </div>
  </div>

  <div v-if="showRedeemModal" class="modal-mask" @click.self="showRedeemModal = false">
    <div class="modal wide">
      <h2>批量 Redeem</h2>
      <p>加载选中账户的可赎回状态，并确认批量执行。</p>
      <div class="modal-grid">
        <div class="modal-pane">
          <h4>操作面板</h4>
          <div class="modal-actions">
            <button class="ghost" @click="loadRedeemable">加载可 Redeem</button>
            <button @click="redeem">批量 Redeem</button>
          </div>
          <div class="card-sub">仅展示可赎回的模拟数据。</div>
          <div class="card-sub">点击遮罩可关闭弹窗。</div>
        </div>
        <div class="table">
          <div class="table-row header">
            <div></div>
            <div>#</div>
            <div>账户</div>
            <div>市场/Slug</div>
            <div>金额</div>
            <div>状态</div>
          </div>
          <div v-for="r in redeemables" :key="r.id" class="table-row">
            <input type="checkbox" v-model="r.selected" />
            <div>{{ r.index }}</div>
            <div>{{ r.address }}</div>
            <div>{{ r.market }}</div>
            <div>{{ r.amount }}</div>
            <div>{{ r.status }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div v-if="showHedgeGuide" class="modal-mask" @click.self="showHedgeGuide = false">
    <div class="modal wide">
      <h2>对刷操作流程</h2>
      <p>建议按照以下流程执行，避免价格磨损与深度不足。</p>
      <div class="flow-row">
        <div class="flow-step">
          <strong>1. 选择账户</strong>
          <div>勾选参与对刷的钱包</div>
        </div>
        <span class="flow-arrow">→</span>
        <div class="flow-step">
          <strong>2. 加载市场</strong>
          <div>输入 slug 并加载盘口</div>
        </div>
        <span class="flow-arrow">→</span>
        <div class="flow-step">
          <strong>3. 评估深度</strong>
          <div>查看 YES/NO 深度是否充足</div>
        </div>
        <span class="flow-arrow">→</span>
        <div class="flow-step">
          <strong>4. 设置金额</strong>
          <div>输入 price 与 size</div>
        </div>
        <span class="flow-arrow">→</span>
        <div class="flow-step">
          <strong>5. 同时下单</strong>
          <div>YES/NO 同时买入</div>
        </div>
        <span class="flow-arrow">→</span>
        <div class="flow-step">
          <strong>6. 等待结算</strong>
          <div>避免提前卖出导致磨损</div>
        </div>
      </div>
      <div class="inline">
        <button class="ghost" @click="showHedgeGuide = false">关闭</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, reactive, ref } from "vue";

const tabs = [
  {
    id: "accounts",
    title: "账户管理",
    subtitle: "导入 / 交易量 / Redeem",
    description: "批量管理账户、交易量与可 Redeem 状态。",
  },
  {
    id: "hedge",
    title: "双数对刷",
    subtitle: "Yes / No 同时买",
    description: "按奇偶账户配对，进行对冲式下单。",
  },
];

const activeTabId = ref(tabs[0].id);
const activeTab = computed(() => tabs.find((t) => t.id === activeTabId.value));

const privateKeys = ref("");
const wallets = reactive<any[]>([]);
const slug = ref("");
const market = ref<any>(null);
const side = ref("BUY");
const price = ref("0.5");
const size = ref("10");
const proxy = ref("");
const batchRule = ref("");
const logs = ref<string[]>([]);
const redeemables = ref<any[]>([
  { id: "rd-1", index: 1, address: "0x9f1e...b21c", market: "epl-ars-liv-2026-01-08", amount: "42.30", status: "待处理", selected: true },
  { id: "rd-2", index: 2, address: "0x8c2a...09d4", market: "khamenei-out-by-june-30-747", amount: "0.00", status: "不可赎回", selected: false },
  { id: "rd-3", index: 3, address: "0x3b7d...c81f", market: "nba-lal-bos-2026-01-08", amount: "18.95", status: "待处理", selected: true }
]);
const showNotice = ref(true);
const showImportModal = ref(false);
const showRedeemModal = ref(false);
const showHedgeGuide = ref(false);
const importMode = ref<"paste" | "csv">("paste");
const showVolumes = ref(false);

const log = (message: string) => {
  const ts = new Date().toLocaleTimeString();
  logs.value.unshift(`[${ts}] ${message}`);
};

const selectedCount = computed(() => wallets.filter((w) => w.selected).length);

const importWallets = () => {
  const lines = privateKeys.value.split(/\r?\n/).map((l) => l.trim()).filter(Boolean);
  wallets.splice(0, wallets.length);
  lines.forEach((pk, idx) => {
    wallets.push({
      id: `${idx}-${pk.slice(0, 6)}`,
      index: idx + 1,
      address: `0x${pk.slice(-8)}`,
      balance: (Math.random() * 200).toFixed(2),
      volume: (Math.random() * 5000).toFixed(2),
      reward: (Math.random() * 150).toFixed(2),
      status: "可用",
      selected: true,
    });
  });
  log(`导入 ${lines.length} 个账户`);
};

const seedWallets = () => {
  wallets.splice(0, wallets.length);
  Array.from({ length: 10 }).forEach((_, idx) => {
    wallets.push({
      id: `seed-${idx}`,
      index: idx + 1,
      address: `0x${Math.random().toString(16).slice(2, 10)}...${Math.random().toString(16).slice(2, 6)}`,
      balance: (Math.random() * 200).toFixed(2),
      volume: (Math.random() * 5000).toFixed(2),
      reward: (Math.random() * 150).toFixed(2),
      status: "可用",
      selected: idx % 2 === 0,
    });
  });
};

const loadCsv = (evt: Event) => {
  const input = evt.target as HTMLInputElement;
  if (!input.files?.length) return;
  const file = input.files[0];
  const reader = new FileReader();
  reader.onload = () => {
    const text = String(reader.result || "");
    privateKeys.value = text
      .split(/\r?\n/)
      .map((line) => line.split(",")[0].trim())
      .filter(Boolean)
      .join("\n");
    importWallets();
    showImportModal.value = false;
  };
  reader.readAsText(file);
};

const confirmImport = () => {
  importWallets();
  showImportModal.value = false;
};

const clearWallets = () => {
  wallets.splice(0, wallets.length);
  log("已清空账户列表");
};

const loadMarket = () => {
  market.value = {
    title: "Will Lakers beat Celtics tonight?",
    outcomes: ["Lakers", "Celtics"],
    endTime: "2026-01-08 11:00",
    settlementTime: "2026-01-08 12:00",
    orderbook: {
      yesBid: (0.42 + Math.random() * 0.05).toFixed(2),
      yesAsk: (0.5 + Math.random() * 0.05).toFixed(2),
      noBid: (0.45 + Math.random() * 0.05).toFixed(2),
      noAsk: (0.53 + Math.random() * 0.05).toFixed(2),
    },
    depth: {
      yes: `${(Math.random() * 2000 + 500).toFixed(0)} USDC`,
      no: `${(Math.random() * 2000 + 500).toFixed(0)} USDC`,
      yesPct: Math.round(Math.random() * 60 + 20),
      noPct: Math.round(Math.random() * 60 + 20),
    },
  };
  log(`加载市场: ${slug.value || "mock"}`);
};

const batchOrder = () => {
  const count = wallets.filter((w) => w.selected).length;
  log(`批量下单 ${count} 个账户: ${side.value} ${price.value} x ${size.value}`);
};

const hedge = () => {
  const count = wallets.filter((w) => w.selected).length;
  log(`对冲：${count} 个账户，YES/NO 同时买 (mock)`);
};


const loadRedeemable = () => {
  redeemables.value = wallets.map((w, idx) => ({
    id: `rd-${w.id}`,
    index: idx + 1,
    address: w.address,
    market: idx % 2 === 0 ? "epl-ars-liv-2026-01-08" : "nba-lal-bos-2026-01-08",
    amount: (Math.random() * 120).toFixed(2),
    status: Math.random() > 0.4 ? "待处理" : "不可赎回",
    selected: Math.random() > 0.6,
  }));
  log("加载可 Redeem 账户 (mock)");
};

const redeem = () => {
  const count = redeemables.value.filter((r) => r.selected && r.canRedeem).length;
  log(`批量 Redeem: ${count} 个账户 (mock)`);
};

const saveConfig = () => {
  log(`保存配置: proxy=${proxy.value || "-"}, rule=${batchRule.value || "-"}`);
};

const openRedeemModal = () => {
  showRedeemModal.value = true;
  loadRedeemable();
};

const loadVolumes = () => {
  wallets.forEach((w) => {
    w.volume = (Math.random() * 5000).toFixed(2);
  });
  showVolumes.value = true;
  log("加载账户交易量 (mock)");
};

seedWallets();
</script>
