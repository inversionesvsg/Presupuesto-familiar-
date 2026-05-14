export default function BudgetApp() { const categories = [ 'Casa', 'Comida', 'Gasolina', 'Servicios', 'Entretenimiento', 'Ahorros', 'Tarjetas', 'Otros' ];

const [transactions, setTransactions] = React.useState(() => { const saved = localStorage.getItem('family-budget-transactions'); return saved ? JSON.parse(saved) : []; });

const [form, setForm] = React.useState({ date: '', description: '', category: 'Comida', amount: '', type: 'Gasto' });

React.useEffect(() => { localStorage.setItem('family-budget-transactions', JSON.stringify(transactions)); }, [transactions]);

const addTransaction = () => { if (!form.description || !form.amount || !form.date) return;

const newTransaction = {
  id: Date.now(),
  ...form,
  amount: parseFloat(form.amount)
};

setTransactions([newTransaction, ...transactions]);

setForm({
  date: '',
  description: '',
  category: 'Comida',
  amount: '',
  type: 'Gasto'
});

};

const deleteTransaction = (id) => { setTransactions(transactions.filter((t) => t.id !== id)); };

const income = transactions .filter((t) => t.type === 'Ingreso') .reduce((sum, t) => sum + t.amount, 0);

const expenses = transactions .filter((t) => t.type === 'Gasto') .reduce((sum, t) => sum + t.amount, 0);

const balance = income - expenses;

const categoryTotals = categories.map((cat) => { const total = transactions .filter((t) => t.category === cat && t.type === 'Gasto') .reduce((sum, t) => sum + t.amount, 0);

return {
  category: cat,
  total
};

});

return ( <div className="min-h-screen bg-gray-100 p-4 md:p-8"> <div className="max-w-6xl mx-auto space-y-6"> <div className="bg-white rounded-3xl shadow-lg p-6"> <h1 className="text-3xl font-bold mb-2">Presupuesto Familiar</h1> <p className="text-gray-500"> Administra ingresos y gastos en tiempo real. </p> </div>

<div className="grid grid-cols-1 md:grid-cols-3 gap-4">
      <div className="bg-white rounded-3xl shadow p-5">
        <h2 className="text-sm text-gray-500 mb-2">Ingresos</h2>
        <p className="text-3xl font-bold text-green-600">
          ${income.toFixed(2)}
        </p>
      </div>

      <div className="bg-white rounded-3xl shadow p-5">
        <h2 className="text-sm text-gray-500 mb-2">Gastos</h2>
        <p className="text-3xl font-bold text-red-600">
          ${expenses.toFixed(2)}
        </p>
      </div>

      <div className="bg-white rounded-3xl shadow p-5">
        <h2 className="text-sm text-gray-500 mb-2">Balance</h2>
        <p className={`text-3xl font-bold ${balance >= 0 ? 'text-blue-600' : 'text-red-600'}`}>
          ${balance.toFixed(2)}
        </p>
      </div>
    </div>

    <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div className="bg-white rounded-3xl shadow p-6 space-y-4">
        <h2 className="text-2xl font-semibold">Agregar Movimiento</h2>

        <div>
          <label className="block text-sm mb-1">Fecha</label>
          <input
            type="date"
            value={form.date}
            onChange={(e) => setForm({ ...form, date: e.target.value })}
            className="w-full border rounded-xl p-3"
          />
        </div>

        <div>
          <label className="block text-sm mb-1">Descripción</label>
          <input
            type="text"
            placeholder="Ej: Walmart"
            value={form.description}
            onChange={(e) => setForm({ ...form, description: e.target.value })}
            className="w-full border rounded-xl p-3"
          />
        </div>

        <div className="grid grid-cols-2 gap-3">
          <div>
            <label className="block text-sm mb-1">Categoría</label>
            <select
              value={form.category}
              onChange={(e) => setForm({ ...form, category: e.target.value })}
              className="w-full border rounded-xl p-3"
            >
              {categories.map((cat) => (
                <option key={cat}>{cat}</option>
              ))}
            </select>
          </div>

          <div>
            <label className="block text-sm mb-1">Tipo</label>
            <select
              value={form.type}
              onChange={(e) => setForm({ ...form, type: e.target.value })}
              className="w-full border rounded-xl p-3"
            >
              <option>Gasto</option>
              <option>Ingreso</option>
            </select>
          </div>
        </div>

        <div>
          <label className="block text-sm mb-1">Monto</label>
          <input
            type="number"
            placeholder="0.00"
            value={form.amount}
            onChange={(e) => setForm({ ...form, amount: e.target.value })}
            className="w-full border rounded-xl p-3"
          />
        </div>

        <button
          onClick={addTransaction}
          className="w-full bg-black text-white rounded-2xl p-4 font-semibold hover:opacity-90 transition"
        >
          Guardar Movimiento
        </button>
      </div>

      <div className="bg-white rounded-3xl shadow p-6">
        <h2 className="text-2xl font-semibold mb-4">Gastos por Categoría</h2>

        <div className="space-y-4">
          {categoryTotals.map((item) => (
            <div key={item.category}>
              <div className="flex justify-between text-sm mb-1">
                <span>{item.category}</span>
                <span>${item.total.toFixed(2)}</span>
              </div>

              <div className="w-full bg-gray-200 rounded-full h-3 overflow-hidden">
                <div
                  className="bg-black h-3 rounded-full"
                  style={{
                    width: `${Math.min(item.total / 20, 100)}%`
                  }}
                />
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>

    <div className="bg-white rounded-3xl shadow p-6 overflow-auto">
      <div className="flex items-center justify-between mb-4">
        <h2 className="text-2xl font-semibold">Historial</h2>
        <span className="text-gray-500">
          {transactions.length} movimientos
        </span>
      </div>

      <table className="w-full min-w-[700px]">
        <thead>
          <tr className="border-b text-left text-gray-500">
            <th className="pb-3">Fecha</th>
            <th className="pb-3">Descripción</th>
            <th className="pb-3">Categoría</th>
            <th className="pb-3">Tipo</th>
            <th className="pb-3">Monto</th>
            <th className="pb-3"></th>
          </tr>
        </thead>

        <tbody>
          {transactions.map((t) => (
            <tr key={t.id} className="border-b">
              <td className="py-3">{t.date}</td>
              <td className="py-3">{t.description}</td>
              <td className="py-3">{t.category}</td>
              <td className="py-3">{t.type}</td>
              <td className={`py-3 font-semibold ${t.type === 'Ingreso' ? 'text-green-600' : 'text-red-600'}`}>
                ${t.amount.toFixed(2)}
              </td>
              <td className="py-3 text-right">
                <button
                  onClick={() => deleteTransaction(t.id)}
                  className="text-sm text-red-500 hover:underline"
                >
                  Eliminar
                </button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>

    <div className="bg-blue-50 border border-blue-100 rounded-3xl p-6">
      <h3 className="font-bold text-lg mb-2">Cómo compartir esta app</h3>

      <ol className="list-decimal ml-5 space-y-2 text-gray-700">
        <li>Guarda este proyecto en GitHub.</li>
        <li>Publícalo gratis usando Vercel o Netlify.</li>
        <li>Comparte el enlace con tu esposa.</li>
        <li>Ambos podrán actualizarlo desde el celular.</li>
      </ol>
    </div>
  </div>
</div>

); }
