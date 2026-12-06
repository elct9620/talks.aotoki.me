---
theme: '@aotoki/slidev-theme-terraforming'
title: Does Your Agent Need a microVM?
hideInToc: true
mdc: true
routerMode: hash
layout: cover
---

# Does Your Agent Need a microVM?

你的 Agent 需要 microVM 嗎？

---
layout: center
---

<About>
  <Name>蒼時弦也</Name>
  <Title>AI Engineer</Title>
  <Contact>https://blog.aotoki.me/</Contact>
  <Contact>@elct9620</Contact>
</About>

---
layout: center
---

# Agent Sandbox 主流是 microVM
生態系完整，也很容易設定

---
layout: statement
---

# Kobako

以 WebAssembly 為基礎的 In-Process Agent Sandbox

---
layout: statement
---

```ruby {all|1|3-4|6-8|9-12}
sandbox = Sandbox.new

# Bind Ruby Directly
sandbox.bind("Collection", Collection.new([1, 2, 3]))

res = sandbox.eval(<<~RUBY)
  Collection.each { |i| puts i }
RUBY
puts res.stdout
# => 1
# => 2
# => 3
```


---
layout: center
---

# 優勢？

---
layout: diagram
---

<Bars axis-start="0" axis-end="236 ms" :steps="['', 'microVM', 'kobako']">
  <Bar name="kobako" :value="17" text="17 ms" via="mruby">Kobako</Bar>
  <Bar :value="18" text="18 ms" via="mruby">mxc</Bar>
  <Bar :value="236" text="236 ms" via="mruby">Docker</Bar>
  <Bar name="microVM" :value="125" text="≥ 125 ms" via="規格下限">microVM</Bar>
</Bars>

<Caption>冷啟動</Caption>

---
layout: diagram
---

<Bars axis-start="0" axis-end="185 ms" :steps="['', 'microVM', 'kobako']">
  <Bar name="kobako" :value="0.4" text="0.4 ms" via="mruby">Kobako</Bar>
  <Bar :value="10" text="10 ms" via="mruby">mxc</Bar>
  <Bar :value="185" text="185 ms" via="mruby">Docker</Bar>
  <Bar name="microVM" :value="125" text="≥ 125 ms" via="規格下限">microVM</Bar>
</Bars>

<Caption>熱啟動</Caption>

---
layout: diagram
---

<Bars axis-start="0" axis-end="23 ms" :steps="['', 'microVM', 'kobako']">
  <Bar name="kobako" :value="0.36" text="0.36 ms" via="mruby">Kobako</Bar>
  <Bar :value="10" text="10 ms" via="熱啟動">mxc</Bar>
  <Bar :value="23" text="23 ms" via="mruby">Docker</Bar>
  <Bar name="microVM" :value="16" text="16 ms" via="本機實測">microVM</Bar>
</Bars>

<Caption>Pool（事先準備，佔用記憶體）</Caption>

---
layout: diagram
---

<Bars axis-start="0" axis-end="46 MiB" :steps="['', 'microVM', 'kobako']">
  <Bar name="kobako" :value="0.1" text="約 0.1 MiB" via="mruby">Kobako</Bar>
  <Bar :value="1.8" text="1.8 MiB" via="mruby">mxc</Bar>
  <Bar :value="11.5" text="11.5 MiB" via="mruby">Docker</Bar>
  <Bar name="microVM" :value="46" text="46 MiB" via="mruby">microVM</Bar>
</Bars>

<Caption>記憶體（每個實例）</Caption>

---
layout: diagram
---

<Map2D
  x-start="啟動快"
  x-end="啟動慢"
  y-start="記憶體少"
  y-end="記憶體多"
  :steps="['microvm', 'container', 'process', 'wasm']"
>
  <Point name="microvm" :x="68" :y="92">microVM</Point>
  <Point name="container" :x="71" :y="76">Container</Point>
  <Point name="process" :x="50" :y="56">Process</Point>
  <Point name="wasm" :x="27" :y="25" tone="gunJyo">In-Process (Wasm)</Point>
</Map2D>

<!--
X：熱啟動中位數的 log（0.01 ms → 10 s），x = 100/6 × log10(t ÷ 0.01 ms)，三張座標圖相同；microVM 用 Firecracker 規格下限 125 ms
Y：每個實例不共用的記憶體的 log（0.01 MiB → 100 MiB），y = 25 × log10(m ÷ 0.01 MiB)；microVM 46 MiB 是本機實測
同直譯器（mruby）量測：Wasm 0.43 ms／0.1 MiB、Process (mxc) 10 ms／1.8 MiB、Container (Docker) 185 ms／11.5 MiB、microVM ≥ 125 ms／46 MiB
-->


---
layout: diagram
---

<Map2D
  x-start="啟動快"
  x-end="啟動慢"
  y-start="隔離弱"
  y-end="隔離強"
  :steps="['microvm', 'container', 'process', 'wasm', 'wasm']"
>
  <Point name="microvm" :x="68" :y="90">microVM</Point>
  <Point name="container" :x="71" :y="38">Container</Point>
  <Point name="process" :x="50" :y="12">Process</Point>
  <Point name="wasm" :x="27" :y="64" tone="gunJyo">In-Process (Wasm)</Point>
</Map2D>

<Caption>
  <Line>microVM 隔離最好，功能完整</Line>
  <Line>Container 隔離不錯，功能完整</Line>
  <Line>Process 隔離簡單，功能完整</Line>
  <Line>Wasm 隔離略好，功能有限</Line>
  <Line>Wasm 適合輕量、只需要腳本的環境</Line>
</Caption>

<!--
X：熱啟動中位數的 log（0.01 ms → 10 s），x = 100/6 × log10(t ÷ 0.01 ms)；同直譯器（mruby）量測，microVM 用 Firecracker 推估 125 ms
Y：邊界類型的順序，等距呈現，只代表排序、不代表強度倍數。隔離只看逃出邊界要突破什麼；權限（預設能碰到什麼）不算在內
Process：只有 namespace，量測用的 mxc 0.4.1 即是如此，bwrap 啟動參數沒有 seccomp（crmne/microsoft-mxc d7ba62b 的 bwrap_command.rs）→ 12
口頭說明（圖上不畫）：bwrap 支援由呼叫端傳入 seccomp 規則（--seccomp／--add-seccomp-fd），加上後和 Container 同為「namespace + seccomp」，落在同一層；同層內各有強弱（非特權 user namespace 對上 Docker 的容器內 root、AppArmor），不再分高低
Container (Docker)：namespace 加預設的 seccomp 與 cap-drop → 38
Wasm (kobako)：runtime 的邊界，不經過 kernel；但在行程內，逃出後落在主機行程（Wasmtime 有過逃逸 CVE）→ 64
microVM：hypervisor 的邊界 → 90
依據：arXiv 2606.08433（隔離與產品設定分開、引擎類別是主要訊號、不合成單一分數）；shayon.dev〈Let's discuss sandbox isolation〉的強度順序（Namespaces < Seccomp < gVisor、WASM* < MicroVM）；Cloudflare Workers 安全模型（isolation 與 API design 分開）
-->


---
layout: center
---

# Agent Sandbox 需要細粒度的檢查

---
layout: statement
---

大多是從 Kernel 著手，像是 eBPF、seccomp、ptrace 攔截處理，microVM 還是需要

---
layout: diagram
---

<Stage column>
  <Group>
    <Block name="userspace" color="tamago">Userspace</Block>
    <Stroke dir="right" label="syscall" :labels="['syscall', 'calls']" />
    <Block name="kernel" color="tamago">Kernel</Block>
    <Stroke dir="right" label="calls" :labels="['syscall', 'calls']" hidden />
    <Block color="tamago" hidden>Driver</Block>
  </Group>

  <Stroke dir="down" label="asks" :hidden="$clicks < 3" />

  <Group>
    <Block hidden>Userspace</Block>
    <Stroke dir="right" label="syscall" :labels="['syscall', 'calls']" hidden />
    <Block name="supervisor" :hidden="$clicks < 3">Supervisor</Block>
    <Stroke dir="right" label="relays" :labels="['syscall', 'calls']" :hidden="$clicks < 4" />
    <Block name="network" :hidden="$clicks < 4">Network</Block>
  </Group>

  <Focus :steps="[null, 'userspace', 'kernel', ['kernel', 'supervisor'], ['supervisor', 'network'], null]" />
</Stage>

<Caption>
  <Line>microVM 通常是 Linux</Line>
  <Line>使用者發出連線請求</Line>
  <Line>Kernel 用 seccomp 攔截</Line>
  <Line>Kernel 轉送到 Supervisor</Line>
  <Line>Supervisor 發出連線</Line>
  <Line>讓對外連線受控</Line>
</Caption>

<!--
NVIDIA OpenShell 的網路攔截：Agent 發起連線 → Kernel 的 seccomp（user notification）攔下 TCP 連線與 DNS 查詢 → 交給 sandbox 外的 Supervisor 依 host、port、執行檔比對政策（OPA）→ 允許時由 Supervisor 開真正的連線並轉送；容器／VM 層關掉直接網路
來源：docs.nvidia.com/openshell/latest/about/architecture、docs.nvidia.com/openshell/v0.1.11/security/best-practices.md
-->

---
layout: statement
---

```ruby {all|1-5|7|4,8}
sandbox.network(:github) do |net|
  net.endpoint "api.github.com", port: 443
  net.endpoint "uploads.github.com", port: 443
  net.policy(:connect) { |conn| conn.host == "api.github.com" }
end

sandbox.eval('TCPSocket.new("api.github.com", 443)')
sandbox.eval('TCPSocket.new("uploads.github.com", 443)')
```

<Caption>
  <Line>Kobako 也採這個架構</Line>
  <Line>每個沙盒都能獨立設定規則</Line>
  <Line>符合條件會放行</Line>
  <Line>不符合條件則拒絕</Line>
</Caption>

<!--
policy(:connect) 收到 Kobako::Network::Connection(host, port, protocol)；host 是腳本指定的名稱，不是解析後的位址（lib/kobako/network.rb 74–76 行）
回傳 falsy 時，沙盒裡的 TCPSocket.new 拿到 Errno::EACCES（docs/spec/behavior/network.md 342–344 行）
-->

---
layout: statement
---

```ruby {all|1-3|5|2,6}
sandbox.mount("/data", Bind.new("/srv/shared")) do |path|
  path.start_with?("/data/public/")
end

sandbox.eval('File.read("/data/public/a.txt")')
sandbox.eval('File.read("/data/secret.txt")')
```

<Caption>
  <Line>檔案存取也用相同方式設計</Line>
  <Line>每個掛載點都能獨立設定規則</Line>
  <Line>符合條件會放行</Line>
  <Line>不符合條件則拒絕</Line>
</Caption>

---
layout: diagram
---

<Stage column>
  <Group>
    <Block name="userspace" color="tamago">Userspace</Block>
    <Stroke dir="right" label="syscall" :labels="['syscall', 'calls']" />
    <Block name="kernel" color="tamago">Kernel</Block>
    <Stroke dir="right" label="calls" :labels="['syscall', 'calls']" />
    <Block name="driver" color="tamago">Driver</Block>
  </Group>

  <Stroke dir="down" label="asks" :hidden="$clicks < 3" />

  <Block name="policy" :hidden="$clicks < 3">Ruby Policy</Block>

  <Focus :steps="[null, 'userspace', 'kernel', ['kernel', 'policy'], 'driver', null]" />
</Stage>

<Caption>
  <Line>Kobako 把 Wasm 運行環境拆分成相同架構</Line>
  <Line>當嘗試在沙盒讀取檔案時</Line>
  <Line>WASI 標準發出 syscall 轉發到 Kernel</Line>
  <Line>Kobako 允許透過安全機制對外確認</Line>
  <Line>通過權限管理後，放行讓驅動處理</Line>
  <Line>讓 Ruby 扮演 Linux Security Module 的角色</Line>
</Caption>

---
layout: section
---

# In-Process 搭配 WebAssembly 的特有問題

---
layout: diagram
---

<Stage>
  <Group column>
    <Block name="a">Thread A</Block>
    <Stroke dir="down" label="等待" flip :hidden="$clicks < 3" />
    <Block name="data" color="gray">/data lock</Block>
  </Group>

  <Group column gap="calc(var(--spacing-block-h) + var(--tf-stroke-min) + 2 * var(--tf-stage-gap) - var(--tf-stroke-head))">
    <Stroke dir="right" label="持有" :hidden="$clicks < 1" />
    <Stroke dir="left" label="持有" flip :hidden="$clicks < 2" />
  </Group>

  <Group column>
    <Block name="gvl" color="gray">GVL</Block>
    <Stroke dir="up" label="等待" :hidden="$clicks < 4" />
    <Block name="b">Thread B</Block>
  </Group>

  <Focus :steps="[null, ['a', 'gvl'], ['b', 'data'], ['a', 'data'], ['b', 'gvl'], null]" />
</Stage>

<Caption>
  <Line>兩條 Thread 和兩把鎖</Line>
  <Line>Thread A 持有 GVL</Line>
  <Line>Thread B 持有 /data lock</Line>
  <Line>Thread A 想使用 /data lock</Line>
  <Line>Thread B 要確認權限，需要 GVL</Line>
  <Line>需要的鎖互相被對方持有，無法完成任務釋放</Line>
</Caption>

---
layout: center
---

# 經典的 Deadlock 問題，調整設計就能解開

---
layout: diagram
---

<Stage>
  <Group column>
    <Block name="a">Thread A</Block>
    <Stroke dir="down" :label="$clicks >= 6 ? '持有' : '等待'" :labels="['等待', '持有']" flip :hidden="$clicks < 3 || $clicks >= 7" />
    <Block name="data" color="gray">/data lock</Block>
  </Group>

  <Group column gap="calc(var(--spacing-block-h) + var(--tf-stroke-min) + 2 * var(--tf-stage-gap) - var(--tf-stroke-head))">
    <Stroke dir="right" label="持有" :hidden="$clicks < 1 || ($clicks >= 3 && $clicks < 6) || $clicks >= 7" />
    <Stroke dir="left" label="持有" flip :hidden="$clicks < 1 || $clicks >= 5" />
  </Group>

  <Group column>
    <Block name="gvl" color="gray">GVL</Block>
    <Stroke dir="up" :label="$clicks >= 4 ? '持有' : '等待'" :labels="['等待', '持有']" :hidden="$clicks < 2 || $clicks >= 5" />
    <Block name="b">Thread B</Block>
  </Group>

  <Focus :steps="[null, ['a', 'gvl', 'b', 'data'], ['b', 'gvl'], ['a', 'gvl', 'data'], ['gvl', 'b'], 'b', ['a', 'gvl', 'data'], null]" />
</Stage>

<Caption>
  <Line>兩條 Thread 和兩把鎖</Line>
  <Line>Thread A 和 B 各自持有一半</Line>
  <Line>Thread B 需要 GVL</Line>
  <Line>Thread A 拿不到 /data lock，先釋放 GVL</Line>
  <Line>Thread B 拿到 GVL 完成檢查</Line>
  <Line>Thread B 釋放所有的鎖</Line>
  <Line>Thread A 順利拿到所有鎖，完成任務</Line>
  <Line>沒有 Deadlock 產生</Line>
</Caption>

---
layout: center
---

# WebAssembly 剛好是生態系的缺口

---
layout: diagram
---

<Stage column>
  <Group>
    <Block name="long">Full Capability</Block>
    <Stroke dir="right" />
    <Block name="microvm">microVM</Block>
  </Group>

  <Group>
    <Block name="short" :hidden="$clicks < 2">Script</Block>
    <Stroke dir="right" :hidden="$clicks < 2" />
    <Block name="wasm" color="tamago" :hidden="$clicks < 2">WebAssembly</Block>
  </Group>

  <Focus :steps="[null, ['long', 'microvm'], ['short', 'wasm'], 'wasm', null]" />
</Stage>

<Caption>
  <Line>Agent 根據能力需求選擇</Line>
  <Line>需要完整能力的任務，使用 microVM 才能實現</Line>
  <Line>簡單、一次性腳本，使用 WebAssembly 更快更彈性</Line>
  <Line>Code Mode 就是案例，Pi 用 QuickJS 來解這類問題</Line>
  <Line>近期也開始有 unkernel 這類嘗試，未來可能會更多</Line>
</Caption>

---
layout: center
---

# Run MaNy Sandbox in Ruby with WebAssembly

下個月的 RubyJam 會更深入討論跟 Ruby 深度整合

<!--
DATA: 活動連結（待提供）
-->
