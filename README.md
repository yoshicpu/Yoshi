<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Techno Secure</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
  <style>
    :root {
      --bg: #0a0a0a;
      --card: #141414;
      --border: #2a2a2a;
      --accent: #00d4aa;
      --accent2: #00a8ff;
      --text: #e8e8e8;
      --muted: #888;
      --danger: #ff4d4d;
      --warning: #ffaa00;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
    }
    /* SIDEBAR */
    .sidebar {
      width: 240px;
      background: #0f0f0f;
      border-right: 1px solid var(--border);
      padding: 20px 0;
      position: fixed;
      height: 100vh;
      overflow-y: auto;
    }
    .logo {
      text-align: center;
      padding: 10px 20px 30px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 20px;
    }
    .logo h1 {
      font-size: 1.4rem;
      color: var(--accent);
      letter-spacing: 1px;
    }
    .logo span { font-size: 0.75rem; color: var(--muted); }
    .nav-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 24px;
      cursor: pointer;
      color: var(--muted);
      transition: all 0.2s;
      font-size: 0.95rem;
    }
    .nav-item:hover, .nav-item.active {
      background: rgba(0,212,170,0.08);
      color: var(--accent);
      border-right: 3px solid var(--accent);
    }
    .nav-item i { width: 20px; text-align: center; }

    /* MAIN */
    .main {
      margin-left: 240px;
      flex: 1;
      padding: 30px;
      max-width: 1400px;
    }
    .page { display: none; }
    .page.active { display: block; }
    h2 { margin-bottom: 24px; font-weight: 600; font-size: 1.6rem; }
    h2 span { color: var(--accent); }

    /* CARDS */
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 20px;
    }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; }
    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      text-align: center;
    }
    .stat-card .value { font-size: 1.8rem; font-weight: 700; color: var(--accent); }
    .stat-card .label { color: var(--muted); font-size: 0.85rem; margin-top: 4px; }

    /* FORMS */
    .form-row { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 12px; }
    .form-group { flex: 1; min-width: 180px; }
    label { display: block; font-size: 0.8rem; color: var(--muted); margin-bottom: 4px; }
    input, select, textarea {
      width: 100%;
      background: #1a1a1a;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.95rem;
    }
    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--accent);
    }
    textarea { resize: vertical; min-height: 80px; }

    /* BUTTONS */
    .btn {
      padding: 10px 18px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      transition: all 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }
    .btn-primary { background: var(--accent); color: #000; }
    .btn-primary:hover { background: #00b894; }
    .btn-secondary { background: #2a2a2a; color: var(--text); }
    .btn-secondary:hover { background: #3a3a3a; }
    .btn-danger { background: var(--danger); color: #fff; }
    .btn-whatsapp { background: #25D366; color: #fff; }
    .btn-whatsapp:hover { background: #1da851; }
    .btn-sm { padding: 6px 12px; font-size: 0.8rem; }

    /* TABLES */
    table { width: 100%; border-collapse: collapse; }
    th, td { padding: 12px 10px; text-align: left; border-bottom: 1px solid var(--border); }
    th { color: var(--muted); font-size: 0.8rem; font-weight: 600; text-transform: uppercase; }
    tr:hover td { background: rgba(255,255,255,0.02); }
    .badge {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 20px;
      font-size: 0.75rem;
      font-weight: 600;
    }
    .badge-agendada { background: rgba(0,168,255,0.15); color: var(--accent2); }
    .badge-andamento { background: rgba(255,170,0,0.15); color: var(--warning); }
    .badge-concluida { background: rgba(0,212,170,0.15); color: var(--accent); }
    .badge-baixo { background: rgba(255,77,77,0.15); color: var(--danger); }

    /* MODAL */
    .modal-overlay {
      position: fixed; inset: 0;
      background: rgba(0,0,0,0.7);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 1000;
    }
    .modal-overlay.show { display: flex; }
    .modal {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      width: 90%;
      max-width: 700px;
      max-height: 90vh;
      overflow-y: auto;
      padding: 28px;
    }
    .modal h3 { margin-bottom: 20px; color: var(--accent); }

    /* SIGNATURE */
    #signatureCanvas {
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #1a1a1a;
      cursor: crosshair;
      width: 100%;
      height: 150px;
    }

    /* ALERT */
    .alert {
      padding: 12px 16px;
      border-radius: 8px;
      margin-bottom: 16px;
      font-size: 0.9rem;
    }
    .alert-warning { background: rgba(255,170,0,0.1); border: 1px solid var(--warning); color: var(--warning); }
    .alert-danger { background: rgba(255,77,77,0.1); border: 1px solid var(--danger); color: var(--danger); }

    .actions { display: flex; gap: 8px; flex-wrap: wrap; }
    .empty { text-align: center; padding: 40px; color: var(--muted); }

    @media (max-width: 768px) {
      .sidebar { width: 70px; }
      .sidebar .nav-item span, .logo h1, .logo span { display: none; }
      .main { margin-left: 70px; padding: 16px; }
    }
  </style>
</head>
<body>

<!-- SIDEBAR -->
<div class="sidebar">
  <div class="logo">
    <h1>TECHNO SECURE</h1>
    <span>Sistema de Gestão</span>
  </div>
  <div class="nav-item active" data-page="dashboard"><i class="fas fa-chart-line"></i> <span>Dashboard</span></div>
  <div class="nav-item" data-page="clientes"><i class="fas fa-users"></i> <span>Clientes</span></div>
  <div class="nav-item" data-page="produtos"><i class="fas fa-box"></i> <span>Produtos / Estoque</span></div>
  <div class="nav-item" data-page="orcamentos"><i class="fas fa-file-invoice-dollar"></i> <span>Orçamentos</span></div>
  <div class="nav-item" data-page="os"><i class="fas fa-clipboard-list"></i> <span>Ordens de Serviço</span></div>
  <div class="nav-item" data-page="agenda"><i class="fas fa-calendar-alt"></i> <span>Agenda Manutenção</span></div>
</div>

<!-- MAIN CONTENT -->
<div class="main">

  <!-- ========== DASHBOARD ========== -->
  <div id="dashboard" class="page active">
    <h2>Dashboard <span>Techno Secure</span></h2>
    <div class="grid-3" id="statsCards"></div>
    <div class="card" style="margin-top:24px">
      <h3 style="margin-bottom:16px">Vendas dos Últimos 6 Meses</h3>
      <canvas id="salesChart" height="100"></canvas>
    </div>
    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px">
        <h3>Relatório de Vendas Mensais</h3>
        <button class="btn btn-primary" onclick="gerarRelatorioVendas()"><i class="fas fa-file-pdf"></i> Gerar PDF</button>
      </div>
      <div id="relatorioVendas"></div>
    </div>
  </div>

  <!-- ========== CLIENTES ========== -->
  <div id="clientes" class="page">
    <h2>Clientes</h2>
    <div class="card">
      <button class="btn btn-primary" onclick="abrirModalCliente()"><i class="fas fa-plus"></i> Novo Cliente</button>
    </div>
    <div class="card">
      <table>
        <thead>
          <tr>
            <th>Nome</th>
            <th>Telefone</th>
            <th>Cidade</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody id="tabelaClientes"></tbody>
      </table>
    </div>
  </div>

  <!-- ========== PRODUTOS ========== -->
  <div id="produtos" class="page">
    <h2>Produtos / Estoque</h2>
    <div id="alertasEstoque"></div>
    <div class="card">
      <button class="btn btn-primary" onclick="abrirModalProduto()"><i class="fas fa-plus"></i> Novo Produto</button>
      <button class="btn btn-secondary" onclick="abrirModalEntrada()" style="margin-left:8px"><i class="fas fa-arrow-down"></i> Entrada de Mercadoria</button>
    </div>
    <div class="card">
      <table>
        <thead>
          <tr>
            <th>Produto</th>
            <th>Quantidade</th>
            <th>Mínimo</th>
            <th>Preço</th>
            <th>Status</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody id="tabelaProdutos"></tbody>
      </table>
    </div>
  </div>

  <!-- ========== ORÇAMENTOS ========== -->
  <div id="orcamentos" class="page">
    <h2>Orçamentos</h2>
    <div class="card">
      <button class="btn btn-primary" onclick="abrirModalOrcamento()"><i class="fas fa-plus"></i> Novo Orçamento</button>
    </div>
    <div class="card">
      <table>
        <thead>
          <tr>
            <th>Nº</th>
            <th>Cliente</th>
            <th>Data</th>
            <th>Total</th>
            <th>Status</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody id="tabelaOrcamentos"></tbody>
      </table>
    </div>
  </div>

  <!-- ========== ORDENS DE SERVIÇO ========== -->
  <div id="os" class="page">
    <h2>Ordens de Serviço</h2>
    <div class="card">
      <table>
        <thead>
          <tr>
            <th>Nº OS</th>
            <th>Cliente</th>
            <th>Técnico</th>
            <th>Data Instalação</th>
            <th>Status</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody id="tabelaOS"></tbody>
      </table>
    </div>
  </div>

  <!-- ========== AGENDA ========== -->
  <div id="agenda" class="page">
    <h2>Agenda de Manutenções</h2>
    <div class="card">
      <div class="form-row">
        <div class="form-group">
          <label>Cliente</label>
          <select id="agendaCliente"></select>
        </div>
        <div class="form-group">
          <label>Última Manutenção</label>
          <input type="date" id="agendaUltima" />
        </div>
        <div class="form-group">
          <label>Intervalo</label>
          <select id="agendaIntervalo">
            <option value="6">6 meses</option>
            <option value="12">1 ano</option>
          </select>
        </div>
        <div class="form-group" style="display:flex;align-items:flex-end">
          <button class="btn btn-primary" onclick="salvarAgenda()"><i class="fas fa-save"></i> Salvar</button>
        </div>
      </div>
    </div>
    <div class="card">
      <h3 style="margin-bottom:16px">Próximas Manutenções</h3>
      <table>
        <thead>
          <tr>
            <th>Cliente</th>
            <th>Última</th>
            <th>Próxima</th>
            <th>Status</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody id="tabelaAgenda"></tbody>
      </table>
    </div>
  </div>
</div>

<!-- ========== MODAIS ========== -->
<div class="modal-overlay" id="modalCliente">
  <div class="modal">
    <h3 id="tituloModalCliente">Novo Cliente</h3>
    <input type="hidden" id="clienteId" />
    <div class="form-row">
      <div class="form-group"><label>Nome Completo *</label><input id="cliNome" /></div>
      <div class="form-group"><label>Telefone (WhatsApp) *</label><input id="cliTel" placeholder="11999999999" /></div>
    </div>
    <div class="form-row">
      <div class="form-group"><label>Email</label><input id="cliEmail" type="email" /></div>
      <div class="form-group"><label>CPF/CNPJ</label><input id="cliDoc" /></div>
    </div>
    <div class="form-row">
      <div class="form-group"><label>Endereço</label><input id="cliEndereco" /></div>
      <div class="form-group"><label>Cidade</label><input id="cliCidade" /></div>
    </div>
    <div class="form-group" style="margin-bottom:16px">
      <label>Observações / Notas</label>
      <textarea id="cliNotas"></textarea>
    </div>
    <div class="actions">
      <button class="btn btn-primary" onclick="salvarCliente()">Salvar</button>
      <button class="btn btn-secondary" onclick="fecharModal('modalCliente')">Cancelar</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="modalProduto">
  <div class="modal">
    <h3 id="tituloModalProduto">Novo Produto</h3>
    <input type="hidden" id="produtoId" />
    <div class="form-row">
      <div class="form-group"><label>Nome *</label><input id="prodNome" /></div>
      <div class="form-group"><label>Preço (R$)</label><input id="prodPreco" type="number" step="0.01" /></div>
    </div>
    <div class="form-row">
      <div class="form-group"><label>Quantidade Inicial</label><input id="prodQtd" type="number" value="0" /></div>
      <div class="form-group"><label>Estoque Mínimo</label><input id="prodMin" type="number" value="5" /></div>
    </div>
    <div class="form-group" style="margin-bottom:16px">
      <label>Descrição</label>
      <textarea id="prodDesc"></textarea>
    </div>
    <div class="actions">
      <button class="btn btn-primary" onclick="salvarProduto()">Salvar</button>
      <button class="btn btn-secondary" onclick="fecharModal('modalProduto')">Cancelar</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="modalEntrada">
  <div class="modal">
    <h3>Entrada de Mercadoria</h3>
    <div class="form-row">
      <div class="form-group"><label>Produto</label><select id="entradaProduto"></select></div>
      <div class="form-group"><label>Quantidade</label><input id="entradaQtd" type="number" min="1" value="1" /></div>
    </div>
    <div class="form-group" style="margin-bottom:16px">
      <label>Observação</label>
      <input id="entradaObs" placeholder="Ex: Compra fornecedor X" />
    </div>
    <div class="actions">
      <button class="btn btn-primary" onclick="salvarEntrada()">Registrar Entrada</button>
      <button class="btn btn-secondary" onclick="fecharModal('modalEntrada')">Cancelar</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="modalOrcamento">
  <div class="modal">
    <h3>Novo Orçamento</h3>
    <div class="form-group" style="margin-bottom:12px">
      <label>Cliente *</label>
      <select id="orcCliente"></select>
    </div>
    <div id="itensOrcamento"></div>
    <button class="btn btn-secondary btn-sm" onclick="adicionarItemOrcamento()" style="margin:12px 0"><i class="fas fa-plus"></i> Adicionar Item</button>
    <div style="text-align:right;font-size:1.2rem;margin:16px 0">
      Total: <strong id="orcTotal">R$ 0,00</strong>
    </div>
    <div class="actions">
      <button class="btn btn-primary" onclick="salvarOrcamento()">Salvar Orçamento</button>
      <button class="btn btn-secondary" onclick="fecharModal('modalOrcamento')">Cancelar</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="modalOS">
  <div class="modal">
    <h3>Nova Ordem de Serviço</h3>
    <input type="hidden" id="osOrcamentoId" />
    <div class="form-row">
      <div class="form-group"><label>Técnico Responsável *</label><input id="osTecnico" /></div>
      <div class="form-group"><label>Data de Instalação *</label><input id="osData" type="date" /></div>
    </div>
    <div class="form-group" style="margin-bottom:12px">
      <label>Status</label>
      <select id="osStatus">
        <option value="agendada">Agendada</option>
        <option value="em andamento">Em Andamento</option>
        <option value="concluída">Concluída</option>
      </select>
    </div>
    <div class="form-group" style="margin-bottom:12px">
      <label>Checklist de Equipamentos Instalados</label>
      <div id="osChecklist"></div>
      <button class="btn btn-secondary btn-sm" onclick="addChecklistItem()" style="margin-top:8px"><i class="fas fa-plus"></i> Item</button>
    </div>
    <div class="form-group" style="margin-bottom:12px">
      <label><input type="checkbox" id="osAprovado" /> Cliente aprovou</label>
    </div>
    <div class="form-group" style="margin-bottom:16px">
      <label>Assinatura Digital do Cliente</label>
      <canvas id="signatureCanvas"></canvas>
      <button class="btn btn-secondary btn-sm" onclick="limparAssinatura()" style="margin-top:8px">Limpar</button>
    </div>
    <div class="actions">
      <button class="btn btn-primary" onclick="salvarOS()">Salvar OS</button>
      <button class="btn btn-secondary" onclick="fecharModal('modalOS')">Cancelar</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="modalHistorico">
  <div class="modal" style="max-width:800px">
    <h3>Histórico do Cliente</h3>
    <div id="conteudoHistorico"></div>
    <button class="btn btn-secondary" onclick="fecharModal('modalHistorico')" style="margin-top:16px">Fechar</button>
  </div>
</div>

<script>
// ===================== DATA =====================
let db = {
  clientes: [],
  produtos: [],
  orcamentos: [],
  os: [],
  movimentos: [],
  agendas: [],
  contadores: { cliente: 1, produto: 1, orcamento: 1, os: 1 }
};

function loadDB() {
  const saved = localStorage.getItem('technoSecureDB');
  if (saved) db = JSON.parse(saved);
}
function saveDB() {
  localStorage.setItem('technoSecureDB', JSON.stringify(db));
}

// ===================== NAV =====================
document.querySelectorAll('.nav-item').forEach(item => {
  item.addEventListener('click', () => {
    document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active'));
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    item.classList.add('active');
    document.getElementById(item.dataset.page).classList.add('active');
    if (item.dataset.page === 'dashboard') renderDashboard();
    if (item.dataset.page === 'clientes') renderClientes();
    if (item.dataset.page === 'produtos') renderProdutos();
    if (item.dataset.page === 'orcamentos') renderOrcamentos();
    if (item.dataset.page === 'os') renderOS();
    if (item.dataset.page === 'agenda') renderAgenda();
  });
});

// ===================== CLIENTES =====================
function abrirModalCliente(id = null) {
  document.getElementById('clienteId').value = id || '';
  document.getElementById('tituloModalCliente').textContent = id ? 'Editar Cliente' : 'Novo Cliente';
  if (id) {
    const c = db.clientes.find(x => x.id === id);
    document.getElementById('cliNome').value = c.nome;
    document.getElementById('cliTel').value = c.telefone;
    document.getElementById('cliEmail').value = c.email || '';
    document.getElementById('cliDoc').value = c.doc || '';
    document.getElementById('cliEndereco').value = c.endereco || '';
    document.getElementById('cliCidade').value = c.cidade || '';
    document.getElementById('cliNotas').value = c.notas || '';
  } else {
    ['cliNome','cliTel','cliEmail','cliDoc','cliEndereco','cliCidade','cliNotas'].forEach(id => document.getElementById(id).value = '');
  }
  document.getElementById('modalCliente').classList.add('show');
}

function salvarCliente() {
  const id = document.getElementById('clienteId').value;
  const data = {
    nome: document.getElementById('cliNome').value.trim(),
    telefone: document.getElementById('cliTel').value.replace(/\D/g,''),
    email: document.getElementById('cliEmail').value,
    doc: document.getElementById('cliDoc').value,
    endereco: document.getElementById('cliEndereco').value,
    cidade: document.getElementById('cliCidade').value,
    notas: document.getElementById('cliNotas').value
  };
  if (!data.nome || !data.telefone) return alert('Nome e telefone são obrigatórios');
  if (id) {
    const idx = db.clientes.findIndex(c => c.id == id);
    db.clientes[idx] = { ...db.clientes[idx], ...data };
  } else {
    data.id = db.contadores.cliente++;
    data.criadoEm = new Date().toISOString();
    db.clientes.push(data);
  }
  saveDB();
  fecharModal('modalCliente');
  renderClientes();
}

function renderClientes() {
  const tbody = document.getElementById('tabelaClientes');
  if (!db.clientes.length) {
    tbody.innerHTML = '<tr><td colspan="4" class="empty">Nenhum cliente cadastrado</td></tr>';
    return;
  }
  tbody.innerHTML = db.clientes.map(c => `
    <tr>
      <td>${c.nome}</td>
      <td>${c.telefone}</td>
      <td>${c.cidade || '-'}</td>
      <td class="actions">
        <button class="btn btn-whatsapp btn-sm" onclick="abrirWhatsApp('${c.telefone}','${c.nome}')"><i class="fab fa-whatsapp"></i></button>
        <button class="btn btn-secondary btn-sm" onclick="verHistorico(${c.id})"><i class="fas fa-history"></i></button>
        <button class="btn btn-secondary btn-sm" onclick="abrirModalCliente(${c.id})"><i class="fas fa-edit"></i></button>
        <button class="btn btn-danger btn-sm" onclick="excluirCliente(${c.id})"><i class="fas fa-trash"></i></button>
      </td>
    </tr>
  `).join('');
}

function excluirCliente(id) {
  if (!confirm('Excluir este cliente?')) return;
  db.clientes = db.clientes.filter(c => c.id !== id);
  saveDB();
  renderClientes();
}

function abrirWhatsApp(tel, nome) {
  const msg = encodeURIComponent(`Olá ${nome}, segue o orçamento da Techno Secure...`);
  window.open(`https://wa.me/55${tel}?text=${msg}`, '_blank');
}

function verHistorico(clienteId) {
  const c = db.clientes.find(x => x.id === clienteId);
  const orcs = db.orcamentos.filter(o => o.clienteId === clienteId);
  const oss = db.os.filter(o => o.clienteId === clienteId);
  let html = `<p><strong>${c.nome}</strong> • ${c.telefone}</p>`;
  if (c.notas) html += `<p style="color:var(--muted);margin:8px 0">${c.notas}</p>`;
  html += `<h4 style="margin:16px 0 8px;color:var(--accent)">Orçamentos</h4>`;
  if (!orcs.length) html += '<p class="empty">Nenhum</p>';
  else html += `<table><thead><tr><th>Nº</th><th>Data</th><th>Total</th><th>Status</th></tr></thead><tbody>
    ${orcs.map(o => `<tr><td>#${o.id}</td><td>${formatDate(o.data)}</td><td>R$ ${o.total.toFixed(2)}</td><td>${o.status}</td></tr>`).join('')}
  </tbody></table>`;
  html += `<h4 style="margin:16px 0 8px;color:var(--accent)">Ordens de Serviço</h4>`;
  if (!oss.length) html += '<p class="empty">Nenhuma</p>';
  else html += `<table><thead><tr><th>Nº</th><th>Técnico</th><th>Data</th><th>Status</th></tr></thead><tbody>
    ${oss.map(o => `<tr><td>#${o.id}</td><td>${o.tecnico}</td><td>${formatDate(o.dataInstalacao)}</td><td><span class="badge badge-${o.status.replace(' ','').replace('í','i')}">${o.status}</span></td></tr>`).join('')}
  </tbody></table>`;
  document.getElementById('conteudoHistorico').innerHTML = html;
  document.getElementById('modalHistorico').classList.add('show');
}

// ===================== PRODUTOS =====================
function abrirModalProduto(id = null) {
  document.getElementById('produtoId').value = id || '';
  document.getElementById('tituloModalProduto').textContent = id ? 'Editar Produto' : 'Novo Produto';
  if (id) {
    const p = db.produtos.find(x => x.id === id);
    document.getElementById('prodNome').value = p.nome;
    document.getElementById('prodPreco').value = p.preco;
    document.getElementById('prodQtd').value = p.quantidade;
    document.getElementById('prodMin').value = p.minimo;
    document.getElementById('prodDesc').value = p.descricao || '';
  } else {
    ['prodNome','prodPreco','prodDesc'].forEach(id => document.getElementById(id).value = '');
    document.getElementById('prodQtd').value = 0;
    document.getElementById('prodMin').value = 5;
  }
  document.getElementById('modalProduto').classList.add('show');
}

function salvarProduto() {
  const id = document.getElementById('produtoId').value;
  const data = {
    nome: document.getElementById('prodNome').value.trim(),
    preco: parseFloat(document.getElementById('prodPreco').value) || 0,
    quantidade: parseInt(document.getElementById('prodQtd').value) || 0,
    minimo: parseInt(document.getElementById('prodMin').value) || 0,
    descricao: document.getElementById('prodDesc').value
  };
  if (!data.nome) return alert('Nome obrigatório');
  if (id) {
    const idx = db.produtos.findIndex(p => p.id == id);
    db.produtos[idx] = { ...db.produtos[idx], ...data };
  } else {
    data.id = db.contadores.produto++;
    db.produtos.push(data);
  }
  saveDB();
  fecharModal('modalProduto');
  renderProdutos();
}

function renderProdutos() {
  const tbody = document.getElementById('tabelaProdutos');
  const alertas = document.getElementById('alertasEstoque');
  const baixos = db.produtos.filter(p => p.quantidade <= p.minimo);
  alertas.innerHTML = baixos.length
    ? `<div class="alert alert-warning"><i class="fas fa-exclamation-triangle"></i> ${baixos.length} produto(s) com estoque baixo!</div>`
    : '';
  if (!db.produtos.length) {
    tbody.innerHTML = '<tr><td colspan="6" class="empty">Nenhum produto</td></tr>';
    return;
  }
  tbody.innerHTML = db.produtos.map(p => `
    <tr>
      <td>${p.nome}</td>
      <td>${p.quantidade}</td>
      <td>${p.minimo}</td>
      <td>R$ ${p.preco.toFixed(2)}</td>
      <td>${p.quantidade <= p.minimo ? '<span class="badge badge-baixo">Baixo</span>' : '<span class="badge badge-concluida">OK</span>'}</td>
      <td class="actions">
        <button class="btn btn-secondary btn-sm" onclick="abrirModalProduto(${p.id})"><i class="fas fa-edit"></i></button>
        <button class="btn btn-danger btn-sm" onclick="excluirProduto(${p.id})"><i class="fas fa-trash"></i></button>
      </td>
    </tr>
  `).join('');
}

function excluirProduto(id) {
  if (!confirm('Excluir produto?')) return;
  db.produtos = db.produtos.filter(p => p.id !== id);
  saveDB();
  renderProdutos();
}

function abrirModalEntrada() {
  const sel = document.getElementById('entradaProduto');
  sel.innerHTML = db.produtos.map(p => `<option value="${p.id}">${p.nome} (atual: ${p.quantidade})</option>`).join('');
  document.getElementById('entradaQtd').value = 1;
  document.getElementById('entradaObs').value = '';
  document.getElementById('modalEntrada').classList.add('show');
}

function salvarEntrada() {
  const pid = parseInt(document.getElementById('entradaProduto').value);
  const qtd = parseInt(document.getElementById('entradaQtd').value);
  const obs = document.getElementById('entradaObs').value;
  const p = db.produtos.find(x => x.id === pid);
  if (!p || qtd < 1) return alert('Dados inválidos');
  p.quantidade += qtd;
  db.movimentos.push({
    tipo: 'entrada',
    produtoId: pid,
    quantidade: qtd,
    obs,
    data: new Date().toISOString()
  });
  saveDB();
  fecharModal('modalEntrada');
  renderProdutos();
  alert('Entrada registrada!');
}

// ===================== ORÇAMENTOS =====================
let itensTemp = [];

function abrirModalOrcamento() {
  const sel = document.getElementById('orcCliente');
  sel.innerHTML = db.clientes.map(c => `<option value="${c.id}">${c.nome}</option>`).join('');
  itensTemp = [];
  document.getElementById('itensOrcamento').innerHTML = '';
  document.getElementById('orcTotal').textContent = 'R$ 0,00';
  adicionarItemOrcamento();
  document.getElementById('modalOrcamento').classList.add('show');
}

function adicionarItemOrcamento() {
  const idx = itensTemp.length;
  itensTemp.push({ produtoId: null, qtd: 1, preco: 0 });
  const div = document.createElement('div');
  div.className = 'form-row';
  div.id = `item-${idx}`;
  div.innerHTML = `
    <div class="form-group">
      <label>Produto</label>
      <select onchange="atualizarItem(${idx}, this.value, 'produto')">
        <option value="">Selecione</option>
        ${db.produtos.map(p => `<option value="${p.id}">${p.nome} - R$ ${p.preco.toFixed(2)}</option>`).join('')}
      </select>
    </div>
    <div class="form-group" style="max-width:100px">
      <label>Qtd</label>
      <input type="number" min="1" value="1" onchange="atualizarItem(${idx}, this.value, 'qtd')" />
    </div>
    <div class="form-group" style="max-width:120px">
      <label>Subtotal</label>
      <input type="text" id="sub-${idx}" value="R$ 0,00" disabled />
    </div>
  `;
  document.getElementById('itensOrcamento').appendChild(div);
}

function atualizarItem(idx, val, tipo) {
  if (tipo === 'produto') {
    const p = db.produtos.find(x => x.id == val);
    itensTemp[idx].produtoId = p ? p.id : null;
    itensTemp[idx].preco = p ? p.preco : 0;
  } else {
    itensTemp[idx].qtd = parseInt(val) || 1;
  }
  const sub = itensTemp[idx].preco * itensTemp[idx].qtd;
  document.getElementById(`sub-${idx}`).value = `R$ ${sub.toFixed(2)}`;
  const total = itensTemp.reduce((s, i) => s + (i.preco * i.qtd), 0);
  document.getElementById('orcTotal').textContent = `R$ ${total.toFixed(2)}`;
}

function salvarOrcamento() {
  const clienteId = parseInt(document.getElementById('orcCliente').value);
  const itens = itensTemp.filter(i => i.produtoId);
  if (!clienteId || !itens.length) return alert('Selecione cliente e pelo menos 1 item');
  const total = itens.reduce((s, i) => s + i.preco * i.qtd, 0);
  const orc = {
    id: db.contadores.orcamento++,
    clienteId,
    itens,
    total,
    data: new Date().toISOString(),
    status: 'pendente'
  };
  db.orcamentos.push(orc);
  saveDB();
  fecharModal('modalOrcamento');
  renderOrcamentos();
}

function renderOrcamentos() {
  const tbody = document.getElementById('tabelaOrcamentos');
  if (!db.orcamentos.length) {
    tbody.innerHTML = '<tr><td colspan="6" class="empty">Nenhum orçamento</td></tr>';
    return;
  }
  tbody.innerHTML = db.orcamentos.slice().reverse().map(o => {
    const c = db.clientes.find(x => x.id === o.clienteId);
    return `
      <tr>
        <td>#${o.id}</td>
        <td>${c ? c.nome : '-'}</td>
        <td>${formatDate(o.data)}</td>
        <td>R$ ${o.total.toFixed(2)}</td>
        <td>${o.status}</td>
        <td class="actions">
          <button class="btn btn-primary btn-sm" onclick="gerarPDFOrcamento(${o.id})"><i class="fas fa-file-pdf"></i></button>
          <button class="btn btn-secondary btn-sm" onclick="criarOSDeOrcamento(${o.id})"><i class="fas fa-clipboard-list"></i> OS</button>
          ${c ? `<button class="btn btn-whatsapp btn-sm" onclick="abrirWhatsApp('${c.telefone}','${c.nome}')"><i class="fab fa-whatsapp"></i></button>` : ''}
        </td>
      </tr>
    `;
  }).join('');
}

function gerarPDFOrcamento(id) {
  const o = db.orcamentos.find(x => x.id === id);
  const c = db.clientes.find(x => x.id === o.clienteId);
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  doc.setFontSize(18);
  doc.text('TECHNO SECURE', 105, 20, { align: 'center' });
  doc.setFontSize(12);
  doc.text('Orçamento de Serviços', 105, 28, { align: 'center' });
  doc.setFontSize(10);
  doc.text(`Orçamento Nº: ${o.id}`, 20, 45);
  doc.text(`Data: ${formatDate(o.data)}`, 20, 52);
  doc.text(`Cliente: ${c.nome}`, 20, 62);
  doc.text(`Telefone: ${c.telefone}`, 20, 69);
  if (c.endereco) doc.text(`Endereço: ${c.endereco}`, 20, 76);
  let y = 90;
  doc.text('Itens:', 20, y);
  y += 8;
  o.itens.forEach(i => {
    const p = db.produtos.find(x => x.id === i.produtoId);
    doc.text(`${p ? p.nome : 'Item'}  x${i.qtd}  -  R$ ${(i.preco * i.qtd).toFixed(2)}`, 25, y);
    y += 7;
  });
  y += 5;
  doc.setFontSize(12);
  doc.text(`TOTAL: R$ ${o.total.toFixed(2)}`, 20, y);
  doc.save(`Orcamento_TechnoSecure_${o.id}.pdf`);
}

// ===================== OS =====================
let signaturePad = null;

function initSignature() {
  const canvas = document.getElementById('signatureCanvas');
  const ctx = canvas.getContext('2d');
  canvas.width = canvas.offsetWidth;
  canvas.height = 150;
  let drawing = false;
  canvas.onmousedown = e => { drawing = true; ctx.beginPath(); ctx.moveTo(e.offsetX, e.offsetY); };
  canvas.onmousemove = e => {
    if (!drawing) return;
    ctx.lineTo(e.offsetX, e.offsetY);
    ctx.strokeStyle = '#00d4aa';
    ctx.lineWidth = 2;
    ctx.stroke();
  };
  canvas.onmouseup = () => drawing = false;
  canvas.onmouseleave = () => drawing = false;
}

function limparAssinatura() {
  const canvas = document.getElementById('signatureCanvas');
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function criarOSDeOrcamento(orcId) {
  const o = db.orcamentos.find(x => x.id === orcId);
  document.getElementById('osOrcamentoId').value = orcId;
  document.getElementById('osTecnico').value = '';
  document.getElementById('osData').value = '';
  document.getElementById('osStatus').value = 'agendada';
  document.getElementById('osAprovado').checked = false;
  document.getElementById('osChecklist').innerHTML = '';
  // pré-preenche checklist com itens do orçamento
  o.itens.forEach(i => {
    const p = db.produtos.find(x => x.id === i.produtoId);
    addChecklistItem(p ? p.nome : 'Item');
  });
  limparAssinatura();
  setTimeout(initSignature, 100);
  document.getElementById('modalOS').classList.add('show');
}

function addChecklistItem(texto = '') {
  const div = document.createElement('div');
  div.className = 'form-row';
  div.style.marginBottom = '6px';
  div.innerHTML = `
    <input type="text" class="check-item" value="${texto}" placeholder="Equipamento instalado" style="flex:1" />
    <label style="display:flex;align-items:center;gap:6px;margin-left:8px">
      <input type="checkbox" class="check-ok" /> OK
    </label>
  `;
  document.getElementById('osChecklist').appendChild(div);
}

function salvarOS() {
  const orcId = parseInt(document.getElementById('osOrcamentoId').value);
  const o = db.orcamentos.find(x => x.id === orcId);
  const tecnico = document.getElementById('osTecnico').value.trim();
  const dataInst = document.getElementById('osData').value;
  if (!tecnico || !dataInst) return alert('Técnico e data são obrigatórios');
  const checklist = [];
  document.querySelectorAll('#osChecklist .form-row').forEach(row => {
    const txt = row.querySelector('.check-item').value;
    const ok = row.querySelector('.check-ok').checked;
    if (txt) checklist.push({ item: txt, ok });
  });
  const canvas = document.getElementById('signatureCanvas');
  const assinatura = canvas.toDataURL();
  // baixa estoque
  o.itens.forEach(i => {
    const p = db.produtos.find(x => x.id === i.produtoId);
    if (p) {
      p.quantidade = Math.max(0, p.quantidade - i.qtd);
      db.movimentos.push({
        tipo: 'saida',
        produtoId: i.produtoId,
        quantidade: i.qtd,
        obs: `OS #${db.contadores.os}`,
        data: new Date().toISOString()
      });
    }
  });
  const os = {
    id: db.contadores.os++,
    orcamentoId: orcId,
    clienteId: o.clienteId,
    tecnico,
    dataInstalacao: dataInst,
    status: document.getElementById('osStatus').value,
    checklist,
    aprovado: document.getElementById('osAprovado').checked,
    assinatura,
    criadoEm: new Date().toISOString()
  };
  db.os.push(os);
  o.status = 'convertido';
  saveDB();
  fecharModal('modalOS');
  renderOS();
  renderProdutos();
  alert('OS criada com sucesso!');
}

function renderOS() {
  const tbody = document.getElementById('tabelaOS');
  if (!db.os.length) {
    tbody.innerHTML = '<tr><td colspan="6" class="empty">Nenhuma OS</td></tr>';
    return;
  }
  tbody.innerHTML = db.os.slice().reverse().map(o => {
    const c = db.clientes.find(x => x.id === o.clienteId);
    const badgeClass = o.status === 'agendada' ? 'agendada' : o.status === 'em andamento' ? 'andamento' : 'concluida';
    return `
      <tr>
        <td>#${o.id}</td>
        <td>${c ? c.nome : '-'}</td>
        <td>${o.tecnico}</td>
        <td>${formatDate(o.dataInstalacao)}</td>
        <td><span class="badge badge-${badgeClass}">${o.status}</span></td>
        <td class="actions">
          <button class="btn btn-secondary btn-sm" onclick="verOS(${o.id})"><i class="fas fa-eye"></i></button>
        </td>
      </tr>
    `;
  }).join('');
}

function verOS(id) {
  const o = db.os.find(x => x.id === id);
  const c = db.clientes.find(x => x.id === o.clienteId);
  let html = `
    <p><strong>OS #${o.id}</strong></p>
    <p>Cliente: ${c.nome}</p>
    <p>Técnico: ${o.tecnico}</p>
    <p>Data: ${formatDate(o.dataInstalacao)}</p>
    <p>Status: ${o.status}</p>
    <p>Cliente aprovou: ${o.aprovado ? 'Sim' : 'Não'}</p>
    <h4 style="margin:12px 0 6px">Checklist</h4>
    <ul>${o.checklist.map(i => `<li>${i.item} ${i.ok ? '✅' : '⬜'}</li>`).join('')}</ul>
  `;
  if (o.assinatura && o.assinatura.length > 50) {
    html += `<h4 style="margin:12px 0 6px">Assinatura</h4><img src="${o.assinatura}" style="max-width:100%;border:1px solid #333;border-radius:8px" />`;
  }
  document.getElementById('conteudoHistorico').innerHTML = html;
  document.getElementById('modalHistorico').classList.add('show');
}

// ===================== AGENDA =====================
function renderAgenda() {
  const sel = document.getElementById('agendaCliente');
  sel.innerHTML = db.clientes.map(c => `<option value="${c.id}">${c.nome}</option>`).join('');
  const tbody = document.getElementById('tabelaAgenda');
  if (!db.agendas.length) {
    tbody.innerHTML = '<tr><td colspan="5" class="empty">Nenhuma manutenção agendada</td></tr>';
    return;
  }
  const hoje = new Date();
  tbody.innerHTML = db.agendas.map(a => {
    const c = db.clientes.find(x => x.id === a.clienteId);
    const prox = new Date(a.proxima);
    const diff = Math.ceil((prox - hoje) / (1000*60*60*24));
    let status = 'OK';
    let badge = 'concluida';
    if (diff < 0) { status = 'Atrasada'; badge = 'baixo'; }
    else if (diff <= 30) { status = `Em ${diff} dias`; badge = 'andamento'; }
    return `
      <tr>
        <td>${c ? c.nome : '-'}</td>
        <td>${formatDate(a.ultima)}</td>
        <td>${formatDate(a.proxima)}</td>
        <td><span class="badge badge-${badge}">${status}</span></td>
        <td>
          ${c ? `<button class="btn btn-whatsapp btn-sm" onclick="abrirWhatsApp('${c.telefone}','${c.nome}')"><i class="fab fa-whatsapp"></i></button>` : ''}
        </td>
      </tr>
    `;
  }).join('');
}

function salvarAgenda() {
  const clienteId = parseInt(document.getElementById('agendaCliente').value);
  const ultima = document.getElementById('agendaUltima').value;
  const meses = parseInt(document.getElementById('agendaIntervalo').value);
  if (!clienteId || !ultima) return alert('Preencha os campos');
  const d = new Date(ultima);
  d.setMonth(d.getMonth() + meses);
  const proxima = d.toISOString().split('T')[0];
  // remove agenda antiga do mesmo cliente
  db.agendas = db.agendas.filter(a => a.clienteId !== clienteId);
  db.agendas.push({ clienteId, ultima, proxima, intervalo: meses });
  saveDB();
  renderAgenda();
  alert('Agenda salva!');
}

// ===================== DASHBOARD =====================
function renderDashboard() {
  const mesAtual = new Date().getMonth();
  const anoAtual = new Date().getFullYear();
  const vendasMes = db.os.filter(o => {
    const d = new Date(o.criadoEm);
    return d.getMonth() === mesAtual && d.getFullYear() === anoAtual;
  });
  const totalMes = vendasMes.reduce((s, o) => {
    const orc = db.orcamentos.find(x => x.id === o.orcamentoId);
    return s + (orc ? orc.total : 0);
  }, 0);
  document.getElementById('statsCards').innerHTML = `
    <div class="stat-card"><div class="value">${db.clientes.length}</div><div class="label">Clientes</div></div>
    <div class="stat-card"><div class="value">${db.os.length}</div><div class="label">OS Realizadas</div></div>
    <div class="stat-card"><div class="value">R$ ${totalMes.toFixed(0)}</div><div class="label">Vendas do Mês</div></div>
    <div class="stat-card"><div class="value">${db.produtos.filter(p => p.quantidade <= p.minimo).length}</div><div class="label">Estoque Baixo</div></div>
  `;
  // gráfico
  const meses = [];
  const valores = [];
  for (let i = 5; i >= 0; i--) {
    const d = new Date(anoAtual, mesAtual - i, 1);
    meses.push(d.toLocaleString('pt-BR', { month: 'short' }));
    const total = db.os.filter(o => {
      const od = new Date(o.criadoEm);
      return od.getMonth() === d.getMonth() && od.getFullYear() === d.getFullYear();
    }).reduce((s, o) => {
      const orc = db.orcamentos.find(x => x.id === o.orcamentoId);
      return s + (orc ? orc.total : 0);
    }, 0);
    valores.push(total);
  }
  const ctx = document.getElementById('salesChart').getContext('2d');
  if (window.salesChart) window.salesChart.destroy();
  window.salesChart = new Chart(ctx, {
    type: 'bar',
    data: {
      labels: meses,
      datasets: [{
        label: 'Vendas (R$)',
        data: valores,
        backgroundColor: 'rgba(0,212,170,0.6)',
        borderColor: '#00d4aa',
        borderWidth: 1
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { display: false } },
      scales: {
        y: { beginAtZero: true, ticks: { color: '#888' }, grid: { color: '#222' } },
        x: { ticks: { color: '#888' }, grid: { color: '#222' } }
      }
    }
  });
  // relatório texto
  let rel = '<table><thead><tr><th>Mês</th><th>Qtd OS</th><th>Total</th></tr></thead><tbody>';
  for (let i = 5; i >= 0; i--) {
    const d = new Date(anoAtual, mesAtual - i, 1);
    const oss = db.os.filter(o => {
      const od = new Date(o.criadoEm);
      return od.getMonth() === d.getMonth() && od.getFullYear() === d.getFullYear();
    });
    const total = oss.reduce((s, o) => {
      const orc = db.orcamentos.find(x => x.id === o.orcamentoId);
      return s + (orc ? orc.total : 0);
    }, 0);
    rel += `<tr><td>${d.toLocaleString('pt-BR',{month:'long',year:'numeric'})}</td><td>${oss.length}</td><td>R$ ${total.toFixed(2)}</td></tr>`;
  }
  rel += '</tbody></table>';
  document.getElementById('relatorioVendas').innerHTML = rel;
}

function gerarRelatorioVendas() {
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  doc.setFontSize(16);
  doc.text('TECHNO SECURE - Relatório de Vendas', 105, 20, { align: 'center' });
  doc.setFontSize(10);
  doc.text(`Gerado em: ${new Date().toLocaleString('pt-BR')}`, 105, 28, { align: 'center' });
  let y = 45;
  const mesAtual = new Date().getMonth();
  const anoAtual = new Date().getFullYear();
  for (let i = 5; i >= 0; i--) {
    const d = new Date(anoAtual, mesAtual - i, 1);
    const oss = db.os.filter(o => {
      const od = new Date(o.criadoEm);
      return od.getMonth() === d.getMonth() && od.getFullYear() === d.getFullYear();
    });
    const total = oss.reduce((s, o) => {
      const orc = db.orcamentos.find(x => x.id === o.orcamentoId);
      return s + (orc ? orc.total : 0);
    }, 0);
    doc.text(`${d.toLocaleString('pt-BR',{month:'long',year:'numeric'})}: ${oss.length} OS - R$ ${total.toFixed(2)}`, 20, y);
    y += 10;
  }
  doc.save('Relatorio_Vendas_TechnoSecure.pdf');
}

// ===================== UTILS =====================
function fecharModal(id) {
  document.getElementById(id).classList.remove('show');
}
function formatDate(str) {
  if (!str) return '-';
  const d = new Date(str);
  return d.toLocaleDateString('pt-BR');
}

// INIT
loadDB();
renderDashboard();
renderClientes();
renderProdutos();
renderOrcamentos();
renderOS();
renderAgenda();
</script>
</body>
</html>
