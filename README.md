# Gastos-Fe
Public
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#1c1917" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Gastos" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>Gastos.</title>

  <!-- Ícone (SVG inline base64) -->
  <link rel="icon" href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48cmVjdCB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgcng9IjI0IiBmaWxsPSIjMWMxOTE3Ii8+PHRleHQgeD0iNTAlIiB5PSI1OCUiIGZvbnQtZmFtaWx5PSJzZXJpZiIgZm9udC1zaXplPSI1NSIgZm9udC13ZWlnaHQ9IjMwMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZmlsbD0iI2ZhZmFmOSI+RzwvdGV4dD48Y2lyY2xlIGN4PSI3NSIgY3k9Ijc1IiByPSI2IiBmaWxsPSIjYjQ1MzA5Ii8+PC9zdmc+" />
  <link rel="apple-touch-icon" href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48cmVjdCB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgcng9IjI0IiBmaWxsPSIjMWMxOTE3Ii8+PHRleHQgeD0iNTAlIiB5PSI1OCUiIGZvbnQtZmFtaWx5PSJzZXJpZiIgZm9udC1zaXplPSI1NSIgZm9udC13ZWlnaHQ9IjMwMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZmlsbD0iI2ZhZmFmOSI+RzwvdGV4dD48Y2lyY2xlIGN4PSI3NSIgY3k9Ijc1IiByPSI2IiBmaWxsPSIjYjQ1MzA5Ii8+PC9zdmc+" />

  <!-- Manifest inline -->
  <link rel="manifest" href='data:application/json,{"name":"Gastos","short_name":"Gastos","start_url":".","display":"standalone","background_color":"%23fafaf9","theme_color":"%231c1917","icons":[{"src":"data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48cmVjdCB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgcng9IjI0IiBmaWxsPSIjMWMxOTE3Ii8+PHRleHQgeD0iNTAlIiB5PSI1OCUiIGZvbnQtZmFtaWx5PSJzZXJpZiIgZm9udC1zaXplPSI1NSIgZm9udC13ZWlnaHQ9IjMwMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZmlsbD0iI2ZhZmFmOSI+RzwvdGV4dD48Y2lyY2xlIGN4PSI3NSIgY3k9Ijc1IiByPSI2IiBmaWxsPSIjYjQ1MzA5Ii8+PC9zdmc+","sizes":"512x512","type":"image/svg+xml"}]}' />

  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/recharts@2.12.7/umd/Recharts.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,400;9..144,500;9..144,600;9..144,700&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">

  <style>
    * { -webkit-tap-highlight-color: transparent; }
    html, body { overscroll-behavior-y: contain; }
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background: #fafaf9;
      padding-top: env(safe-area-inset-top);
      padding-bottom: env(safe-area-inset-bottom);
    }
    .font-display { font-family: 'Fraunces', serif; }
    .font-mono { font-family: 'JetBrains Mono', monospace; }
    @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    @keyframes toastIn { from { opacity: 0; transform: translateY(20px) translateX(-50%); } to { opacity: 1; transform: translateY(0) translateX(-50%); } }
    .anim-slide { animation: slideUp 0.3s ease-out; }
    .anim-fade { animation: fadeIn 0.2s ease-out; }
    .anim-toast { animation: toastIn 0.3s ease-out; }
    input[type="number"]::-webkit-outer-spin-button,
    input[type="number"]::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
    input[type="number"] { -moz-appearance: textfield; }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel" data-presets="react">
    const { useState, useEffect, useMemo } = React;
    const { PieChart, Pie, Cell, ResponsiveContainer, BarChart, Bar, XAxis, YAxis, Tooltip } = Recharts;

    const CATEGORIAS = [
      { id: 'alimentacao', nome: 'Alimentação', cor: '#E63946', icone: '🍽️' },
      { id: 'transporte', nome: 'Transporte', cor: '#F4A261', icone: '🚗' },
      { id: 'moradia', nome: 'Moradia', cor: '#2A9D8F', icone: '🏠' },
      { id: 'lazer', nome: 'Lazer', cor: '#264653', icone: '🎮' },
      { id: 'saude', nome: 'Saúde', cor: '#E76F51', icone: '💊' },
      { id: 'educacao', nome: 'Educação', cor: '#8338EC', icone: '📚' },
      { id: 'compras', nome: 'Compras', cor: '#FB5607', icone: '🛍️' },
      { id: 'outros', nome: 'Outros', cor: '#6C757D', icone: '📦' },
    ];

    const CARTOES_PADRAO = [
      { id: 'nubank', nome: 'Nubank', cor: '#8A05BE' },
      { id: 'itau', nome: 'Itaú', cor: '#EC7000' },
      { id: 'dinheiro', nome: 'Dinheiro', cor: '#2A9D8F' },
    ];

    const MESES = ['Janeiro', 'Fevereiro', 'Março', 'Abril', 'Maio', 'Junho', 'Julho', 'Agosto', 'Setembro', 'Outubro', 'Novembro', 'Dezembro'];

    // Storage helpers usando localStorage
    const storage = {
      get: (key) => {
        try {
          const v = localStorage.getItem(key);
          return v ? JSON.parse(v) : null;
        } catch { return null; }
      },
      set: (key, value) => {
        try { localStorage.setItem(key, JSON.stringify(value)); } catch {}
      }
    };

    // Ícones SVG inline (substituindo lucide)
    const Icon = ({ name, size = 16, className = '' }) => {
      const icons = {
        plus: <path d="M12 5v14M5 12h14" />,
        trash: <><path d="M3 6h18M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/><line x1="10" y1="11" x2="10" y2="17"/><line x1="14" y1="11" x2="14" y2="17"/></>,
        wallet: <><path d="M21 12V7H5a2 2 0 0 1 0-4h14v4"/><path d="M3 5v14a2 2 0 0 0 2 2h16v-5"/><path d="M18 12a2 2 0 0 0 0 4h4v-4Z"/></>,
        x: <><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></>,
        chevronLeft: <polyline points="15 18 9 12 15 6"/>,
        chevronRight: <polyline points="9 18 15 12 9 6"/>,
        card: <><rect x="2" y="5" width="20" height="14" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/></>,
        settings: <><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></>,
        check: <polyline points="20 6 9 17 4 12"/>,
      };
      return (
        <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
          {icons[name]}
        </svg>
      );
    };

    function App() {
      const [gastos, setGastos] = useState([]);
      const [orcamento, setOrcamento] = useState(0);
      const [cartoes, setCartoes] = useState(CARTOES_PADRAO);
      const [carregando, setCarregando] = useState(true);

      const [modalAberto, setModalAberto] = useState(false);
      const [modalOrcamento, setModalOrcamento] = useState(false);
      const [modalCartoes, setModalCartoes] = useState(false);

      const [mesAtual, setMesAtual] = useState(new Date().getMonth());
      const [anoAtual, setAnoAtual] = useState(new Date().getFullYear());

      const [valor, setValor] = useState('');
      const [cartaoSelecionado, setCartaoSelecionado] = useState(null);
      const [categoriaSelecionada, setCategoriaSelecionada] = useState(null);
      const [descricao, setDescricao] = useState('');

      const [novoOrcamento, setNovoOrcamento] = useState('');
      const [novoCartao, setNovoCartao] = useState({ nome: '', cor: '#2A9D8F' });
      const [toast, setToast] = useState(null);

      useEffect(() => {
        const g = storage.get('gastos');
        if (g) setGastos(g);
        const o = storage.get('orcamento');
        if (o !== null) setOrcamento(parseFloat(o));
        const c = storage.get('cartoes');
        if (c) setCartoes(c);
        setCarregando(false);
      }, []);

      const salvarGastos = (novos) => {
        setGastos(novos);
        storage.set('gastos', novos);
      };

      const salvarCartoes = (novos) => {
        setCartoes(novos);
        storage.set('cartoes', novos);
      };

      const mostrarToast = (msg) => {
        setToast(msg);
        setTimeout(() => setToast(null), 2000);
      };

      const formatarMoeda = (v) => v.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

      const adicionarGasto = () => {
        const valorNum = parseFloat(valor.replace(',', '.'));
        if (!valorNum || !cartaoSelecionado || !categoriaSelecionada) return;

        const gasto = {
          id: Date.now(),
          descricao: descricao || CATEGORIAS.find(c => c.id === categoriaSelecionada).nome,
          valor: valorNum,
          categoria: categoriaSelecionada,
          cartao: cartaoSelecionado,
          data: new Date().toISOString().split('T')[0],
        };
        salvarGastos([gasto, ...gastos]);

        setValor('');
        setCartaoSelecionado(null);
        setCategoriaSelecionada(null);
        setDescricao('');
        setModalAberto(false);
        mostrarToast(`+ ${formatarMoeda(valorNum)}`);
      };

      const removerGasto = (id) => salvarGastos(gastos.filter(g => g.id !== id));

      const adicionarCartao = () => {
        if (!novoCartao.nome.trim()) return;
        const novo = {
          id: 'cartao_' + Date.now(),
          nome: novoCartao.nome.trim(),
          cor: novoCartao.cor,
        };
        salvarCartoes([...cartoes, novo]);
        setNovoCartao({ nome: '', cor: '#2A9D8F' });
      };

      const removerCartao = (id) => salvarCartoes(cartoes.filter(c => c.id !== id));

      const gastosDoMes = useMemo(() => {
        return gastos.filter(g => {
          const d = new Date(g.data + 'T00:00:00');
          return d.getMonth() === mesAtual && d.getFullYear() === anoAtual;
        });
      }, [gastos, mesAtual, anoAtual]);

      const totalMes = gastosDoMes.reduce((acc, g) => acc + g.valor, 0);
      const restante = orcamento - totalMes;
      const percentualUsado = orcamento > 0 ? (totalMes / orcamento) * 100 : 0;

      const dadosPizza = useMemo(() => {
        const porCat = {};
        gastosDoMes.forEach(g => { porCat[g.categoria] = (porCat[g.categoria] || 0) + g.valor; });
        return Object.entries(porCat)
          .map(([catId, v]) => {
            const cat = CATEGORIAS.find(c => c.id === catId);
            return { name: cat.nome, value: v, cor: cat.cor };
          })
          .sort((a, b) => b.value - a.value);
      }, [gastosDoMes]);

      const dadosBarras = useMemo(() => {
        const dados = [];
        for (let i = 5; i >= 0; i--) {
          const d = new Date(anoAtual, mesAtual - i, 1);
          const total = gastos
            .filter(g => {
              const gd = new Date(g.data + 'T00:00:00');
              return gd.getMonth() === d.getMonth() && gd.getFullYear() === d.getFullYear();
            })
            .reduce((acc, g) => acc + g.valor, 0);
          dados.push({ mes: MESES[d.getMonth()].substring(0, 3), total: parseFloat(total.toFixed(2)) });
        }
        return dados;
      }, [gastos, mesAtual, anoAtual]);

      const gastosPorCartao = useMemo(() => {
        const por = {};
        gastosDoMes.forEach(g => { por[g.cartao] = (por[g.cartao] || 0) + g.valor; });
        return cartoes
          .map(c => ({ ...c, total: por[c.id] || 0 }))
          .filter(c => c.total > 0)
          .sort((a, b) => b.total - a.total);
      }, [gastosDoMes, cartoes]);

      const mudarMes = (delta) => {
        let m = mesAtual + delta, a = anoAtual;
        if (m < 0) { m = 11; a--; }
        if (m > 11) { m = 0; a++; }
        setMesAtual(m); setAnoAtual(a);
      };

      const formatarData = (s) => {
        const d = new Date(s + 'T00:00:00');
        return d.toLocaleDateString('pt-BR', { day: '2-digit', month: 'short' });
      };

      const podeAdicionar = valor && cartaoSelecionado && categoriaSelecionada;

      const abrirNovoGasto = () => {
        setValor('');
        setCartaoSelecionado(null);
        setCategoriaSelecionada(null);
        setDescricao('');
        setModalAberto(true);
      };

      if (carregando) {
        return (
          <div className="min-h-screen bg-stone-50 flex items-center justify-center">
            <div className="text-stone-400 text-sm tracking-widest uppercase">Carregando</div>
          </div>
        );
      }

      return (
        <div className="min-h-screen bg-stone-50 pb-24">
          <div className="max-w-5xl mx-auto px-4 sm:px-6 py-6 sm:py-10">
            <header className="mb-6 sm:mb-10">
              <div className="flex items-center justify-between">
                <div>
                  <h1 className="font-display text-3xl sm:text-5xl font-light text-stone-900 tracking-tight">
                    Gastos<span className="text-amber-700">.</span>
                  </h1>
                  <p className="text-stone-500 text-xs sm:text-sm mt-1 sm:mt-2 tracking-wide">
                    Acompanhamento mensal
                  </p>
                </div>
                <button
                  onClick={() => setModalCartoes(true)}
                  className="p-3 rounded-full hover:bg-stone-200 transition-colors text-stone-600"
                >
                  <Icon name="settings" size={18} />
                </button>
              </div>
            </header>

            <div className="flex items-center justify-center gap-4 mb-6">
              <button onClick={() => mudarMes(-1)} className="p-2 rounded-full hover:bg-stone-200 transition-colors">
                <Icon name="chevronLeft" size={18} />
              </button>
              <div className="text-center">
                <div className="font-display text-xl sm:text-2xl text-stone-900">{MESES[mesAtual]}</div>
                <div className="text-xs text-stone-500 font-mono tracking-wider">{anoAtual}</div>
              </div>
              <button onClick={() => mudarMes(1)} className="p-2 rounded-full hover:bg-stone-200 transition-colors">
                <Icon name="chevronRight" size={18} />
              </button>
            </div>

            <div className="bg-stone-900 text-stone-50 rounded-3xl p-6 mb-4 anim-slide">
              <div className="flex items-center gap-2 text-stone-400 text-xs tracking-widest uppercase mb-2">
                <Icon name="wallet" size={14} /> Total do mês
              </div>
              <div className="font-display text-5xl font-light">
                {formatarMoeda(totalMes)}
              </div>
              {orcamento > 0 && (
                <>
                  <div className="mt-4 h-1.5 bg-stone-700 rounded-full overflow-hidden">
                    <div
                      className="h-full transition-all duration-500"
                      style={{
                        width: `${Math.min(percentualUsado, 100)}%`,
                        background: percentualUsado > 90 ? '#E63946' : percentualUsado > 70 ? '#F4A261' : '#2A9D8F',
                      }}
                    />
                  </div>
                  <div className="flex justify-between mt-2 text-xs font-mono text-stone-400">
                    <span>{percentualUsado.toFixed(0)}% usado</span>
                    <span style={{ color: restante < 0 ? '#FCA5A5' : '#A7F3D0' }}>
                      {restante >= 0 ? `${formatarMoeda(restante)} restante` : `${formatarMoeda(Math.abs(restante))} acima`}
                    </span>
                  </div>
                </>
              )}
              <button
                onClick={() => { setNovoOrcamento(String(orcamento)); setModalOrcamento(true); }}
                className="mt-3 text-xs text-stone-400 hover:text-amber-400 underline underline-offset-2"
              >
                {orcamento > 0 ? 'editar orçamento' : 'definir orçamento'}
              </button>
            </div>

            {gastosPorCartao.length > 0 && (
              <div className="bg-white border border-stone-200 rounded-2xl p-4 sm:p-6 mb-4">
                <h3 className="font-display text-lg text-stone-900 mb-3">Por cartão</h3>
                <div className="space-y-2">
                  {gastosPorCartao.map(c => (
                    <div key={c.id} className="flex items-center justify-between">
                      <div className="flex items-center gap-3">
                        <div className="w-8 h-8 rounded-lg flex items-center justify-center" style={{ background: c.cor + '20' }}>
                          <span style={{ color: c.cor }}><Icon name="card" size={14} /></span>
                        </div>
                        <span className="text-stone-800">{c.nome}</span>
                      </div>
                      <span className="font-mono text-stone-900 font-medium">{formatarMoeda(c.total)}</span>
                    </div>
                  ))}
                </div>
              </div>
            )}

            {gastosDoMes.length > 0 && (
              <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                <div className="bg-white border border-stone-200 rounded-2xl p-4 sm:p-6">
                  <h3 className="font-display text-lg text-stone-900 mb-3">Por categoria</h3>
                  <ResponsiveContainer width="100%" height={200}>
                    <PieChart>
                      <Pie data={dadosPizza} cx="50%" cy="50%" innerRadius={45} outerRadius={80} dataKey="value" paddingAngle={2}>
                        {dadosPizza.map((e, i) => <Cell key={i} fill={e.cor} />)}
                      </Pie>
                      <Tooltip formatter={(v) => formatarMoeda(v)} contentStyle={{ background: '#fafaf9', border: '1px solid #e7e5e4', borderRadius: '8px' }} />
                    </PieChart>
                  </ResponsiveContainer>
                  <div className="space-y-1.5 mt-2">
                    {dadosPizza.slice(0, 4).map((item, i) => (
                      <div key={i} className="flex items-center justify-between text-sm">
                        <div className="flex items-center gap-2">
                          <div className="w-2.5 h-2.5 rounded-full" style={{ background: item.cor }} />
                          <span className="text-stone-700">{item.name}</span>
                        </div>
                        <span className="font-mono text-stone-900 text-xs">{formatarMoeda(item.value)}</span>
                      </div>
                    ))}
                  </div>
                </div>

                <div className="bg-white border border-stone-200 rounded-2xl p-4 sm:p-6">
                  <h3 className="font-display text-lg text-stone-900 mb-3">6 meses</h3>
                  <ResponsiveContainer width="100%" height={250}>
                    <BarChart data={dadosBarras}>
                      <XAxis dataKey="mes" tick={{ fontSize: 11, fill: '#78716c' }} axisLine={false} tickLine={false} />
                      <YAxis tick={{ fontSize: 10, fill: '#78716c' }} axisLine={false} tickLine={false} />
                      <Tooltip formatter={(v) => formatarMoeda(v)} contentStyle={{ background: '#fafaf9', border: '1px solid #e7e5e4', borderRadius: '8px' }} />
                      <Bar dataKey="total" fill="#b45309" radius={[8, 8, 0, 0]} />
                    </BarChart>
                  </ResponsiveContainer>
                </div>
              </div>
            )}

            <div className="bg-white border border-stone-200 rounded-2xl p-4 sm:p-6">
              <h3 className="font-display text-lg text-stone-900 mb-3">Transações</h3>
              {gastosDoMes.length === 0 ? (
                <div className="text-center py-10 text-stone-400">
                  <p className="text-sm">Nenhum gasto neste mês</p>
                  <p className="text-xs mt-1">Toque no + abaixo pra adicionar</p>
                </div>
              ) : (
                <div className="divide-y divide-stone-100">
                  {gastosDoMes.map(g => {
                    const cat = CATEGORIAS.find(c => c.id === g.categoria);
                    const cartao = cartoes.find(c => c.id === g.cartao) || { nome: '—', cor: '#999' };
                    return (
                      <div key={g.id} className="py-3 flex items-center justify-between group">
                        <div className="flex items-center gap-3 flex-1 min-w-0">
                          <div className="w-10 h-10 rounded-full flex items-center justify-center text-lg flex-shrink-0" style={{ background: cat.cor + '20' }}>
                            {cat.icone}
                          </div>
                          <div className="min-w-0 flex-1">
                            <div className="text-stone-900 truncate text-sm sm:text-base">{g.descricao}</div>
                            <div className="text-xs text-stone-500 font-mono flex items-center gap-2 flex-wrap">
                              <span>{formatarData(g.data)}</span>
                              <span>·</span>
                              <span className="flex items-center gap-1">
                                <span className="w-1.5 h-1.5 rounded-full" style={{ background: cartao.cor }} />
                                {cartao.nome}
                              </span>
                            </div>
                          </div>
                        </div>
                        <div className="flex items-center gap-2">
                          <div className="font-mono text-stone-900 font-medium text-sm sm:text-base">{formatarMoeda(g.valor)}</div>
                          <button
                            onClick={() => removerGasto(g.id)}
                            className="text-stone-400 hover:text-red-600 transition-all p-1"
                          >
                            <Icon name="trash" size={14} />
                          </button>
                        </div>
                      </div>
                    );
                  })}
                </div>
              )}
            </div>
          </div>

          <button
            onClick={abrirNovoGasto}
            className="fixed bottom-6 right-6 sm:bottom-8 sm:right-8 w-16 h-16 rounded-full bg-stone-900 hover:bg-amber-700 transition-all text-stone-50 flex items-center justify-center z-30 active:scale-95"
            style={{ boxShadow: '0 10px 30px rgba(28, 25, 23, 0.4)', marginBottom: 'env(safe-area-inset-bottom)' }}
          >
            <Icon name="plus" size={28} />
          </button>

          {toast && (
            <div className="fixed bottom-28 left-1/2 -translate-x-1/2 bg-stone-900 text-stone-50 px-5 py-3 rounded-full text-sm font-medium z-50 anim-toast shadow-xl flex items-center gap-2">
              <span className="text-green-400"><Icon name="check" size={16} /></span>
              {toast}
            </div>
          )}

          {modalAberto && (
            <div className="fixed inset-0 bg-stone-900/50 z-40 anim-fade flex items-end sm:items-center justify-center" onClick={() => setModalAberto(false)}>
              <div
                className="bg-stone-50 w-full sm:max-w-md sm:rounded-3xl rounded-t-3xl p-5 sm:p-6 anim-slide max-h-[92vh] overflow-y-auto"
                onClick={(e) => e.stopPropagation()}
                style={{ paddingBottom: 'calc(1.25rem + env(safe-area-inset-bottom))' }}
              >
                <div className="flex items-center justify-between mb-5">
                  <h2 className="font-display text-2xl text-stone-900">Novo gasto</h2>
                  <button onClick={() => setModalAberto(false)} className="text-stone-400 hover:text-stone-700 p-1">
                    <Icon name="x" size={20} />
                  </button>
                </div>

                <div className="mb-5">
                  <div className="text-xs text-stone-500 tracking-widest uppercase mb-2">1. Valor</div>
                  <div className="relative">
                    <span className="absolute left-4 top-1/2 -translate-y-1/2 text-stone-400 font-display text-2xl">R$</span>
                    <input
                      type="text"
                      inputMode="decimal"
                      value={valor}
                      onChange={(e) => setValor(e.target.value.replace(/[^0-9,.]/g, ''))}
                      placeholder="0,00"
                      autoFocus
                      className="w-full pl-14 pr-4 py-4 border-2 border-stone-200 rounded-2xl focus:outline-none focus:border-amber-700 transition-colors font-display text-3xl bg-white"
                    />
                  </div>
                </div>

                <div className="mb-5">
                  <div className="text-xs text-stone-500 tracking-widest uppercase mb-2 flex items-center justify-between">
                    <span>2. Cartão / Forma</span>
                    <button
                      onClick={() => { setModalAberto(false); setModalCartoes(true); }}
                      className="text-amber-700 hover:text-amber-800 text-[10px] underline underline-offset-2 normal-case tracking-normal"
                    >
                      gerenciar
                    </button>
                  </div>
                  <div className="grid grid-cols-2 gap-2">
                    {cartoes.map(c => (
                      <button
                        key={c.id}
                        onClick={() => setCartaoSelecionado(c.id)}
                        className={`p-3 rounded-2xl border-2 transition-all flex items-center gap-2 ${
                          cartaoSelecionado === c.id
                            ? 'border-stone-900 bg-stone-900 text-stone-50'
                            : 'border-stone-200 bg-white hover:border-stone-300'
                        }`}
                      >
                        <div className="w-7 h-7 rounded-lg flex items-center justify-center flex-shrink-0" style={{ background: c.cor + (cartaoSelecionado === c.id ? '40' : '20') }}>
                          <span style={{ color: c.cor }}><Icon name="card" size={14} /></span>
                        </div>
                        <span className="text-sm truncate text-left">{c.nome}</span>
                      </button>
                    ))}
                  </div>
                </div>

                <div className="mb-5">
                  <div className="text-xs text-stone-500 tracking-widest uppercase mb-2">3. Categoria</div>
                  <div className="grid grid-cols-4 gap-2">
                    {CATEGORIAS.map(cat => (
                      <button
                        key={cat.id}
                        onClick={() => setCategoriaSelecionada(cat.id)}
                        className={`p-2.5 rounded-2xl border-2 transition-all flex flex-col items-center gap-1 ${
                          categoriaSelecionada === cat.id
                            ? 'border-stone-900 bg-stone-900 text-stone-50'
                            : 'border-stone-200 bg-white hover:border-stone-300'
                        }`}
                      >
                        <span className="text-xl">{cat.icone}</span>
                        <span className="text-[10px] leading-tight">{cat.nome}</span>
                      </button>
                    ))}
                  </div>
                </div>

                <details className="mb-4">
                  <summary className="text-xs text-stone-500 cursor-pointer hover:text-stone-700">
                    + adicionar descrição (opcional)
                  </summary>
                  <input
                    type="text"
                    value={descricao}
                    onChange={(e) => setDescricao(e.target.value)}
                    placeholder="Ex: almoço com amigos"
                    className="w-full mt-2 px-4 py-2.5 border border-stone-200 rounded-xl focus:outline-none focus:border-amber-700 transition-colors text-sm"
                  />
                </details>

                <button
                  onClick={adicionarGasto}
                  disabled={!podeAdicionar}
                  className="w-full bg-stone-900 text-stone-50 py-4 rounded-2xl hover:bg-amber-700 transition-colors disabled:opacity-30 disabled:cursor-not-allowed font-medium text-base active:scale-[0.98]"
                >
                  {podeAdicionar ? `Salvar ${formatarMoeda(parseFloat(valor.replace(',', '.')) || 0)}` : 'Preencha os 3 campos'}
                </button>
              </div>
            </div>
          )}

          {modalOrcamento && (
            <div className="fixed inset-0 bg-stone-900/50 z-40 flex items-center justify-center p-4 anim-fade" onClick={() => setModalOrcamento(false)}>
              <div className="bg-white rounded-3xl p-6 w-full max-w-sm anim-slide" onClick={(e) => e.stopPropagation()}>
                <div className="flex items-center justify-between mb-4">
                  <h2 className="font-display text-2xl text-stone-900">Orçamento mensal</h2>
                  <button onClick={() => setModalOrcamento(false)} className="text-stone-400 hover:text-stone-700">
                    <Icon name="x" size={20} />
                  </button>
                </div>
                <input
                  type="number"
                  step="0.01"
                  value={novoOrcamento}
                  onChange={(e) => setNovoOrcamento(e.target.value)}
                  placeholder="0,00"
                  autoFocus
                  className="w-full px-4 py-3 border border-stone-200 rounded-xl focus:outline-none focus:border-amber-700 transition-colors font-mono mb-4"
                />
                <button
                  onClick={() => {
                    const v = parseFloat(novoOrcamento);
                    if (!isNaN(v) && v >= 0) {
                      setOrcamento(v);
                      storage.set('orcamento', String(v));
                      setModalOrcamento(false);
                    }
                  }}
                  className="w-full bg-stone-900 text-stone-50 py-3 rounded-xl hover:bg-amber-700 transition-colors"
                >
                  Salvar
                </button>
              </div>
            </div>
          )}

          {modalCartoes && (
            <div className="fixed inset-0 bg-stone-900/50 z-40 flex items-end sm:items-center justify-center anim-fade" onClick={() => setModalCartoes(false)}>
              <div className="bg-white sm:rounded-3xl rounded-t-3xl p-6 w-full sm:max-w-md anim-slide max-h-[85vh] overflow-y-auto" onClick={(e) => e.stopPropagation()} style={{ paddingBottom: 'calc(1.5rem + env(safe-area-inset-bottom))' }}>
                <div className="flex items-center justify-between mb-4">
                  <h2 className="font-display text-2xl text-stone-900">Cartões</h2>
                  <button onClick={() => setModalCartoes(false)} className="text-stone-400 hover:text-stone-700">
                    <Icon name="x" size={20} />
                  </button>
                </div>
                <p className="text-xs text-stone-500 mb-4">Cadastre os cartões e formas de pagamento que você usa.</p>

                <div className="space-y-2 mb-5">
                  {cartoes.map(c => (
                    <div key={c.id} className="flex items-center justify-between bg-stone-50 rounded-xl p-3">
                      <div className="flex items-center gap-3">
                        <div className="w-8 h-8 rounded-lg flex items-center justify-center" style={{ background: c.cor + '20' }}>
                          <span style={{ color: c.cor }}><Icon name="card" size={14} /></span>
                        </div>
                        <span className="text-stone-800">{c.nome}</span>
                      </div>
                      <button onClick={() => removerCartao(c.id)} className="text-stone-400 hover:text-red-600 p-1">
                        <Icon name="trash" size={14} />
                      </button>
                    </div>
                  ))}
                </div>

                <div className="border-t border-stone-100 pt-4">
                  <div className="text-xs text-stone-500 tracking-widest uppercase mb-2">Adicionar novo</div>
                  <div className="flex gap-2 mb-2">
                    <input
                      type="text"
                      value={novoCartao.nome}
                      onChange={(e) => setNovoCartao({ ...novoCartao, nome: e.target.value })}
                      placeholder="Nome do cartão"
                      className="flex-1 px-3 py-2.5 border border-stone-200 rounded-xl focus:outline-none focus:border-amber-700 text-sm"
                    />
                    <input
                      type="color"
                      value={novoCartao.cor}
                      onChange={(e) => setNovoCartao({ ...novoCartao, cor: e.target.value })}
                      className="w-12 h-11 rounded-xl border border-stone-200 cursor-pointer"
                    />
                  </div>
                  <button
                    onClick={adicionarCartao}
                    disabled={!novoCartao.nome.trim()}
                    className="w-full bg-stone-900 text-stone-50 py-2.5 rounded-xl hover:bg-amber-700 transition-colors disabled:opacity-30 text-sm"
                  >
                    Adicionar cartão
                  </button>
                </div>
              </div>
            </div>
          )}
        </div>
      );
    }

    ReactDOM.createRoot(document.getElementById('root')).render(<App />);
  </script>
</body>
</html>
