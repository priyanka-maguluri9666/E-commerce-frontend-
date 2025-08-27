import React, { createContext, useContext, useEffect, useMemo, useState } from "react";
import axios from "axios";
import { BrowserRouter, Routes, Route, Link, useNavigate } from "react-router-dom";
import { ShoppingCart, LogIn, LogOut, Package2, Search, Trash2, Plus, Minus, CreditCard, Loader2 } from "lucide-react";
import { motion, AnimatePresence } from "framer-motion";

/*
  Single-file React E‑Commerce Frontend
  - Tech: React + TailwindCSS + shadcn/ui + Axios + React Router + Framer Motion
  - Pages: Home (Products), Cart, Checkout, Login/Register (mock), Orders (stub)
  - API: reads from process.env.REACT_APP_API_URL or window.__API_URL__ or defaults to mock
  - You can split this into multiple files later; kept single-file for quick demo & resume.

  Quick start (create-react-app or Vite):
  - Ensure Tailwind is set up; in CRA use postcss config; in Vite it's built-in friendly.
  - Add shadcn/ui if you like, but this file relies only on Tailwind and lucide icons.
  - Set REACT_APP_API_URL (e.g. http://localhost:8000/api) to connect with Django REST.
*/

// ---- Simple UI Primitives (shadcn-like) ----
function cn(...cls) { return cls.filter(Boolean).join(" "); }
const Button = ({ className = "", variant = "default", size = "md", disabled, ...props }) => (
  <button
    disabled={disabled}
    className={cn(
      "inline-flex items-center justify-center gap-2 rounded-2xl border text-sm font-medium transition focus:outline-none focus:ring-2 focus:ring-offset-2",
      variant === "default" && "bg-black text-white border-black hover:bg-black/90",
      variant === "secondary" && "bg-white text-black border-gray-300 hover:bg-gray-50",
      variant === "ghost" && "border-transparent hover:bg-gray-100",
      variant === "danger" && "bg-red-600 text-white border-red-600 hover:bg-red-600/90",
      size === "sm" && "h-9 px-3",
      size === "md" && "h-11 px-4",
      size === "lg" && "h-12 px-6",
      disabled && "opacity-60 cursor-not-allowed",
      className
    )}
    {...props}
  />
);
const Input = ({ className = "", ...props }) => (
  <input className={cn("h-11 w-full rounded-2xl border border-gray-300 px-4 focus:ring-2 focus:ring-black/40 focus:outline-none", className)} {...props} />
);
const Card = ({ className = "", ...props }) => (
  <div className={cn("rounded-3xl border border-gray-200 bg-white shadow-sm", className)} {...props} />
);
const Badge = ({ children }) => (
  <span className="inline-flex items-center rounded-full bg-gray-100 px-3 py-1 text-xs font-semibold text-gray-800">{children}</span>
);

// ---- API helper ----
const API_URL = (typeof window !== 'undefined' && window.__API_URL__) || process.env.REACT_APP_API_URL || "";
async function apiGetProducts() {
  if (!API_URL) {
    // Fallback mock if no API configured
    await new Promise(r => setTimeout(r, 400));
    return [
      { id: 1, name: "Classic Tee", description: "100% cotton oversized fit tee.", price: 799, stock: 25, image: "https://images.unsplash.com/photo-1512436991641-6745cdb1723f?q=80&w=800" },
      { id: 2, name: "Everyday Hoodie", description: "Cozy fleece-lined hoodie.", price: 1799, stock: 12, image: "https://images.unsplash.com/photo-1489987707025-afc232f7ea0f?q=80&w=800" },
      { id: 3, name: "Runner Sneakers", description: "Lightweight running shoes.", price: 2499, stock: 7, image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=800" },
      { id: 4, name: "Minimal Backpack", description: "Water-resistant daily carry.", price: 1999, stock: 18, image: "https://images.unsplash.com/photo-1521575107034-2f2f85d0d3f3?q=80&w=800" },
    ];
  }
  const res = await axios.get(`${API_URL.replace(/\/$/, "")}/products/`);
  return res.data;
}

// ---- Cart & Auth Contexts ----
const CartContext = createContext(null);
const useCart = () => useContext(CartContext);
const AuthContext = createContext(null);
const useAuth = () => useContext(AuthContext);

function CartProvider({ children }) {
  const [items, setItems] = useState(() => {
    const raw = localStorage.getItem("cart");
    return raw ? JSON.parse(raw) : [];
  });
  const total = useMemo(() => items.reduce((s, it) => s + it.price * it.qty, 0), [items]);
  useEffect(() => localStorage.setItem("cart", JSON.stringify(items)), [items]);
  const add = (product) => setItems(prev => {
    const found = prev.find(p => p.id === product.id);
    if (found) return prev.map(p => p.id === product.id ? { ...p, qty: p.qty + 1 } : p);
    return [...prev, { ...product, qty: 1 }];
  });
  const remove = (id) => setItems(prev => prev.filter(p => p.id !== id));
  const inc = (id) => setItems(prev => prev.map(p => p.id === id ? { ...p, qty: p.qty + 1 } : p));
  const dec = (id) => setItems(prev => prev.map(p => p.id === id ? { ...p, qty: Math.max(1, p.qty - 1) } : p));
  const clear = () => setItems([]);
  return (
    <CartContext.Provider value={{ items, add, remove, inc, dec, clear, total }}>
      {children}
    </CartContext.Provider>
  );
}

function AuthProvider({ children }) {
  const [user, setUser] = useState(() => {
    const raw = localStorage.getItem("user");
    return raw ? JSON.parse(raw) : null;
  });
  const login = async (email, password) => {
    // If integrating JWT: await axios.post(`${API_URL}/auth/login/`, { email, password })
    await new Promise(r => setTimeout(r, 400));
    const mock = { id: 1, name: "Priyanka", email };
    setUser(mock);
    localStorage.setItem("user", JSON.stringify(mock));
    return mock;
  };
  const register = async (name, email, password) => {
    await new Promise(r => setTimeout(r, 400));
    const mock = { id: 1, name, email };
    setUser(mock);
    localStorage.setItem("user", JSON.stringify(mock));
    return mock;
  };
  const logout = () => {
    setUser(null);
    localStorage.removeItem("user");
  };
  return (
    <AuthContext.Provider value={{ user, login, register, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// ---- Components ----
function NavBar() {
  const { items } = useCart();
  const { user, logout } = useAuth();
  const [q, setQ] = useState("");
  const navigate = useNavigate();
  return (
    <div className="sticky top-0 z-40 w-full bg-white/80 backdrop-blur supports-[backdrop-filter]:bg-white/60 border-b">
      <div className="mx-auto flex max-w-7xl items-center justify-between px-4 py-3">
        <Link to="/" className="flex items-center gap-2">
          <Package2 className="h-7 w-7" />
          <span className="text-lg font-semibold">ShopEasy</span>
        </Link>
        <div className="hidden md:flex items-center gap-2 w-[40%]">
          <div className="relative w-full">
            <Search className="absolute left-3 top-1/2 -translate-y-1/2 h-5 w-5 text-gray-500" />
            <Input placeholder="Search products..." value={q} onChange={e=>setQ(e.target.value)} className="pl-10" />
          </div>
          <Button variant="secondary" onClick={()=>navigate(`/?q=${encodeURIComponent(q)}`)}>Search</Button>
        </div>
        <div className="flex items-center gap-2">
          {user ? (
            <>
              <span className="hidden sm:block text-sm">Hi, {user.name.split(" ")[0]}</span>
              <Button variant="ghost" onClick={logout}><LogOut className="h-5 w-5" /></Button>
            </>
          ) : (
            <Link to="/auth" className="hidden sm:block"><Button variant="secondary"><LogIn className="mr-2 h-4 w-4"/>Login</Button></Link>
          )}
          <Link to="/cart" className="relative">
            <Button variant="secondary"><ShoppingCart className="h-5 w-5"/></Button>
            {items.length > 0 && (
              <span className="absolute -right-1 -top-1 inline-flex h-5 min-w-[1.25rem] items-center justify-center rounded-full bg-black px-1 text-[10px] font-bold text-white">{items.length}</span>
            )}
          </Link>
        </div>
      </div>
    </div>
  );
}

function ProductCard({ p, onAdd }) {
  return (
    <Card className="overflow-hidden">
      <div className="aspect-square w-full overflow-hidden bg-gray-50">
        <img src={p.image} alt={p.name} className="h-full w-full object-cover transition hover:scale-105" />
      </div>
      <div className="p-4">
        <div className="mb-1 flex items-center justify-between">
          <h3 className="line-clamp-1 text-base font-semibold">{p.name}</h3>
          <Badge>₹{p.price}</Badge>
        </div>
        <p className="mb-3 line-clamp-2 text-sm text-gray-600">{p.description}</p>
        <div className="flex items-center justify-between">
          <span className="text-xs text-gray-500">Stock: {p.stock}</span>
          <Button onClick={() => onAdd(p)} size="sm">Add to Cart</Button>
        </div>
      </div>
    </Card>
  );
}

function ProductsPage() {
  const [loading, setLoading] = useState(true);
  const [products, setProducts] = useState([]);
  const { add } = useCart();
  const [error, setError] = useState("");

  useEffect(() => {
    let alive = true;
    (async () => {
      try {
        setLoading(true);
        const data = await apiGetProducts();
        if (alive) setProducts(data);
      } catch (e) {
        setError("Failed to load products.");
      } finally {
        if (alive) setLoading(false);
      }
    })();
    return () => { alive = false; };
  }, []);

  if (loading) return (
    <div className="mx-auto max-w-7xl px-4 py-10">
      <div className="flex items-center gap-2 text-gray-600"><Loader2 className="h-5 w-5 animate-spin"/> Loading products...</div>
    </div>
  );
  if (error) return (
    <div className="mx-auto max-w-7xl px-4 py-10 text-red-600">{error}</div>
  );

  return (
    <div className="mx-auto max-w-7xl px-4 py-8">
      <div className="mb-6 flex items-end justify-between">
        <div>
          <h1 className="text-2xl font-bold">Products</h1>
          <p className="text-sm text-gray-600">Browse our latest arrivals.</p>
        </div>
      </div>
      <div className="grid gap-6 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
        {products.map(p => (
          <motion.div key={p.id} initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }}>
            <ProductCard p={p} onAdd={add} />
          </motion.div>
        ))}
      </div>
    </div>
  );
}

function CartPage() {
  const { items, inc, dec, remove, total, clear } = useCart();
  const navigate = useNavigate();
  return (
    <div className="mx-auto max-w-5xl px-4 py-8">
      <h1 className="mb-6 text-2xl font-bold">Your Cart</h1>
      {items.length === 0 ? (
        <Card className="p-6 text-center">
          <p className="mb-4 text-gray-600">Your cart is empty.</p>
          <Button onClick={()=>navigate("/")}>Continue Shopping</Button>
        </Card>
      ) : (
        <div className="grid gap-6 lg:grid-cols-3">
          <div className="lg:col-span-2 space-y-3">
            {items.map(it => (
              <Card key={it.id} className="flex items-center gap-4 p-4">
                <img src={it.image} alt={it.name} className="h-20 w-20 rounded-2xl object-cover"/>
                <div className="flex-1">
                  <div className="flex items-center justify-between">
                    <h3 className="font-semibold">{it.name}</h3>
                    <span className="font-semibold">₹{it.price * it.qty}</span>
                  </div>
                  <p className="text-sm text-gray-500">₹{it.price} × {it.qty}</p>
                  <div className="mt-2 flex items-center gap-2">
                    <Button size="sm" variant="secondary" onClick={()=>dec(it.id)}><Minus className="h-4 w-4"/></Button>
                    <span className="min-w-[2ch] text-center">{it.qty}</span>
                    <Button size="sm" onClick={()=>inc(it.id)}><Plus className="h-4 w-4"/></Button>
                    <Button size="sm" variant="danger" className="ml-2" onClick={()=>remove(it.id)}><Trash2 className="h-4 w-4"/></Button>
                  </div>
                </div>
              </Card>
            ))}
          </div>
          <Card className="p-5 h-fit">
            <h3 className="mb-4 text-lg font-semibold">Order Summary</h3>
            <div className="mb-3 flex items-center justify-between text-sm">
              <span>Subtotal</span>
              <span>₹{total}</span>
            </div>
            <div className="mb-4 flex items-center justify-between text-sm">
              <span>Shipping</span>
              <span>₹0</span>
            </div>
            <div className="mb-6 flex items-center justify-between text-base font-semibold">
              <span>Total</span>
              <span>₹{total}</span>
            </div>
            <div className="flex gap-2">
              <Button className="flex-1" onClick={()=>navigate("/checkout")}><CreditCard className="mr-2 h-4 w-4"/>Checkout</Button>
              <Button className="flex-1" variant="secondary" onClick={clear}>Clear</Button>
            </div>
          </Card>
        </div>
      )}
    </div>
  );
}

function AuthPage() {
  const { login, register } = useAuth();
  const [mode, setMode] = useState("login");
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();

  const submit = async (e) => {
    e.preventDefault();
    setLoading(true);
    try {
      if (mode === "login") await login(email, password);
      else await register(name, email, password);
      navigate("/");
    } finally { setLoading(false); }
  };

  return (
    <div className="mx-auto max-w-md px-4 py-10">
      <Card className="p-6">
        <div className="mb-6 flex items-center justify-between">
          <h1 className="text-xl font-bold">{mode === "login" ? "Login" : "Create Account"}</h1>
          <Button variant="ghost" onClick={()=>setMode(m => m === "login" ? "register" : "login")}>{mode === "login" ? "Register" : "Have an account?"}</Button>
        </div>
        <form onSubmit={submit} className="space-y-4">
          {mode === "register" && (
            <div>
              <label className="mb-1 block text-sm">Name</label>
              <Input value={name} onChange={e=>setName(e.target.value)} required />
            </div>
          )}
          <div>
            <label className="mb-1 block text-sm">Email</label>
            <Input type="email" value={email} onChange={e=>setEmail(e.target.value)} required />
          </div>
          <div>
            <label className="mb-1 block text-sm">Password</label>
            <Input type="password" value={password} onChange={e=>setPassword(e.target.value)} required />
          </div>
          <Button type="submit" className="w-full" disabled={loading}>
            {loading ? <><Loader2 className="mr-2 h-4 w-4 animate-spin"/>Please wait</> : (mode === "login" ? "Login" : "Create Account")}
          </Button>
        </form>
      </Card>
    </div>
  );
}

function CheckoutPage() {
  const { user } = useAuth();
  const { items, total, clear } = useCart();
  const navigate = useNavigate();
  const [placing, setPlacing] = useState(false);

  const placeOrder = async () => {
    setPlacing(true);
    try {
      // In real app: call backend to create order & Stripe session
      await new Promise(r => setTimeout(r, 800));
      clear();
      navigate("/thanks");
    } finally { setPlacing(false); }
  };

  if (!items.length) return (
    <div className="mx-auto max-w-3xl px-4 py-10">
      <Card className="p-6 text-center">
        <p className="mb-4">Cart is empty.</p>
        <Link to="/"><Button>Go Shopping</Button></Link>
      </Card>
    </div>
  );

  return (
    <div className="mx-auto max-w-3xl px-4 py-8">
      <h1 className="mb-6 text-2xl font-bold">Checkout</h1>
      <div className="grid gap-6 lg:grid-cols-3">
        <Card className="lg:col-span-2 p-5 space-y-4">
          <h3 className="font-semibold">Shipping Details</h3>
          <div className="grid gap-3 sm:grid-cols-2">
            <Input placeholder="Full Name" defaultValue={user?.name || ""} />
            <Input placeholder="Email" defaultValue={user?.email || ""} />
            <Input placeholder="Address" className="sm:col-span-2" />
            <Input placeholder="City" />
            <Input placeholder="Postal Code" />
          </div>
        </Card>
        <Card className="p-5 h-fit">
          <h3 className="mb-3 font-semibold">Summary</h3>
          <ul className="mb-3 space-y-1 text-sm text-gray-600">
            {items.map(i => (
              <li key={i.id} className="flex justify-between"><span>{i.name} × {i.qty}</span><span>₹{i.price * i.qty}</span></li>
            ))}
          </ul>
          <div className="mb-5 flex items-center justify-between font-semibold">
            <span>Total</span>
            <span>₹{total}</span>
          </div>
          <Button className="w-full" onClick={placeOrder} disabled={placing}>
            {placing ? <><Loader2 className="mr-2 h-4 w-4 animate-spin"/>Placing...</> : <><CreditCard className="mr-2 h-4 w-4"/>Pay & Place Order</>}
          </Button>
        </Card>
      </div>
    </div>
  );
}

function ThankYouPage() {
  return (
    <div className="mx-auto max-w-3xl px-4 py-16 text-center">
      <h1 className="mb-3 text-3xl font-bold">Thank you for your order! 🎉</h1>
      <p className="text-gray-600">We emailed your receipt. You can track orders from your account.</p>
      <div className="mt-6"><Link to="/"><Button>Back to Home</Button></Link></div>
    </div>
  );
}

function Footer() {
  return (
    <footer className="border-t">
      <div className="mx-auto max-w-7xl px-4 py-8 text-sm text-gray-600 flex items-center justify-between">
        <p>© {new Date().getFullYear()} ShopEasy. All rights reserved.</p>
        <div className="flex items-center gap-4">
          <Link to="/" className="hover:underline">Home</Link>
          <Link to="/auth" className="hover:underline">Account</Link>
          <a href="#top" className="hover:underline">Top ↑</a>
        </div>
      </div>
    </footer>
  );
}

// ---- App Root ----
function Shell() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-white to-gray-50">
      <NavBar />
      <Routes>
        <Route path="/" element={<ProductsPage />} />
        <Route path="/cart" element={<CartPage />} />
        <Route path="/checkout" element={<CheckoutPage />} />
        <Route path="/thanks" element={<ThankYouPage />} />
        <Route path="/auth" element={<AuthPage />} />
        <Route path="*" element={<div className="mx-auto max-w-3xl px-4 py-16"><h1 className="text-2xl font-bold">404</h1><p className="text-gray-600">Page not found.</p></div>} />
      </Routes>
      <Footer />
    </div>
  );
}

export default function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <CartProvider>
          <Shell />
        </CartProvider>
      </AuthProvider>
    </BrowserRouter>
  );
}
