<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GreenLeaf Plants</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://unpkg.com/redux@4.2.1/dist/redux.min.js"></script>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f8f9fa;
            color: #333;
        }
        
        /* Header Styles */
        header {
            background-color: #2e7d32;
            color: white;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 10px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav li {
            margin-left: 1.5rem;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem;
            border-radius: 4px;
            transition: background-color 0.3s;
        }
        
        nav a:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }
        
        .cart-icon {
            position: relative;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background-color: #ff5722;
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 0.8rem;
            font-weight: bold;
        }
        
        /* Landing Page Styles */
        .landing {
            height: 100vh;
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://images.unsplash.com/photo-1416879595882-3373a0480b5b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80') no-repeat center center/cover;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 2rem;
        }
        
        .landing h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }
        
        .landing p {
            font-size: 1.2rem;
            max-width: 800px;
            margin-bottom: 2rem;
            line-height: 1.6;
        }
        
        .btn {
            background-color: #2e7d32;
            color: white;
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 4px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.2s;
            text-decoration: none;
            display: inline-block;
        }
        
        .btn:hover {
            background-color: #1b5e20;
            transform: translateY(-2px);
        }
        
        /* Product Listing Styles */
        .product-listing {
            padding: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .product-listing h2 {
            text-align: center;
            margin-bottom: 2rem;
            color: #2e7d32;
            font-size: 2.2rem;
        }
        
        .categories {
            display: flex;
            justify-content: center;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }
        
        .category-btn {
            background-color: #e8f5e9;
            color: #2e7d32;
            border: none;
            padding: 0.5rem 1rem;
            margin: 0 0.5rem 0.5rem;
            border-radius: 20px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        .category-btn.active {
            background-color: #2e7d32;
            color: white;
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
        }
        
        .product-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
        }
        
        .product-card:hover {
            transform: translateY(-5px);
        }
        
        .product-image {
            height: 200px;
            overflow: hidden;
        }
        
        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .product-card:hover .product-image img {
            transform: scale(1.05);
        }
        
        .product-info {
            padding: 1.5rem;
        }
        
        .product-name {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            color: #333;
        }
        
        .product-price {
            font-size: 1.3rem;
            color: #2e7d32;
            font-weight: bold;
            margin-bottom: 1rem;
        }
        
        .add-to-cart {
            width: 100%;
            padding: 0.7rem;
            background-color: #2e7d32;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        .add-to-cart:hover:not(:disabled) {
            background-color: #1b5e20;
        }
        
        .add-to-cart:disabled {
            background-color: #cccccc;
            cursor: not-allowed;
        }
        
        /* Shopping Cart Styles */
        .cart-page {
            padding: 2rem;
            max-width: 1000px;
            margin: 0 auto;
        }
        
        .cart-page h2 {
            text-align: center;
            margin-bottom: 2rem;
            color: #2e7d32;
            font-size: 2.2rem;
        }
        
        .cart-summary {
            background-color: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            margin-bottom: 2rem;
        }
        
        .cart-totals {
            display: flex;
            justify-content: space-between;
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }
        
        .cart-items {
            margin-bottom: 2rem;
        }
        
        .cart-item {
            display: flex;
            align-items: center;
            padding: 1rem 0;
            border-bottom: 1px solid #eee;
        }
        
        .cart-item-image {
            width: 100px;
            height: 100px;
            overflow: hidden;
            border-radius: 8px;
            margin-right: 1.5rem;
        }
        
        .cart-item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .cart-item-details {
            flex-grow: 1;
        }
        
        .cart-item-name {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }
        
        .cart-item-price {
            color: #2e7d32;
            font-weight: bold;
        }
        
        .cart-item-controls {
            display: flex;
            align-items: center;
        }
        
        .quantity-control {
            display: flex;
            align-items: center;
            margin-right: 1.5rem;
        }
        
        .quantity-btn {
            width: 30px;
            height: 30px;
            background-color: #e8f5e9;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
        }
        
        .quantity-value {
            margin: 0 0.7rem;
            font-weight: bold;
        }
        
        .delete-btn {
            background-color: #ff5722;
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            cursor: pointer;
        }
        
        .cart-actions {
            display: flex;
            justify-content: space-between;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
            
            .cart-item {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .cart-item-image {
                margin-bottom: 1rem;
            }
            
            .cart-item-controls {
                width: 100%;
                justify-content: space-between;
                margin-top: 1rem;
            }
            
            .cart-actions {
                flex-direction: column;
                gap: 1rem;
            }
            
            .cart-actions .btn {
                width: 100%;
                text-align: center;
            }
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        // Redux actions
        const ADD_TO_CART = 'ADD_TO_CART';
        const REMOVE_FROM_CART = 'REMOVE_FROM_CART';
        const UPDATE_QUANTITY = 'UPDATE_QUANTITY';
        const CLEAR_CART = 'CLEAR_CART';

        // Action creators
        const addToCart = (plant) => ({
            type: ADD_TO_CART,
            payload: plant
        });

        const removeFromCart = (plantId) => ({
            type: REMOVE_FROM_CART,
            payload: plantId
        });

        const updateQuantity = (plantId, change) => ({
            type: UPDATE_QUANTITY,
            payload: { plantId, change }
        });

        // Initial state
        const initialState = {
            cart: [],
            plants: [
                {
                    id: 1,
                    name: "Snake Plant",
                    price: 24.99,
                    image: "https://images.unsplash.com/photo-1593482892290-6c6dd30e050d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=987&q=80",
                    category: "Beginner Friendly"
                },
                {
                    id: 2,
                    name: "Fiddle Leaf Fig",
                    price: 49.99,
                    image: "https://images.unsplash.com/photo-1530968464165-7a186e30ebd8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1012&q=80",
                    category: "Statement Plants"
                },
                {
                    id: 3,
                    name: "Monstera Deliciosa",
                    price: 34.99,
                    image: "https://images.unsplash.com/photo-1567016256525-0c6abe1b78e4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=987&q=80",
                    category: "Trending"
                },
                {
                    id: 4,
                    name: "ZZ Plant",
                    price: 27.99,
                    image: "https://images.unsplash.com/photo-1596627114211-67ed63c25791?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1012&q=80",
                    category: "Low Light"
                },
                {
                    id: 5,
                    name: "Pothos",
                    price: 19.99,
                    image: "https://images.unsplash.com/photo-1596461404969-9ae70f2830c1?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80",
                    category: "Beginner Friendly"
                },
                {
                    id: 6,
                    name: "Rubber Plant",
                    price: 39.99,
                    image: "https://images.unsplash.com/photo-1569928338-1a5eedc7076f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=987&q=80",
                    category: "Statement Plants"
                }
            ]
        };

        // Reducer
        function plantReducer(state = initialState, action) {
            switch (action.type) {
                case ADD_TO_CART:
                    const existingItem = state.cart.find(item => item.id === action.payload.id);
                    if (existingItem) {
                        return {
                            ...state,
                            cart: state.cart.map(item =>
                                item.id === action.payload.id
                                    ? { ...item, quantity: item.quantity + 1 }
                                    : item
                            )
                        };
                    } else {
                        return {
                            ...state,
                            cart: [...state.cart, { ...action.payload, quantity: 1 }]
                        };
                    }
                
                case REMOVE_FROM_CART:
                    return {
                        ...state,
                        cart: state.cart.filter(item => item.id !== action.payload)
                    };
                
                case UPDATE_QUANTITY:
                    return {
                        ...state,
                        cart: state.cart.map(item => {
                            if (item.id === action.payload.plantId) {
                                const newQuantity = item.quantity + action.payload.change;
                                if (newQuantity <= 0) {
                                    return null;
                                }
                                return { ...item, quantity: newQuantity };
                            }
                            return item;
                        }).filter(Boolean)
                    };
                
                case CLEAR_CART:
                    return {
                        ...state,
                        cart: []
                    };
                
                default:
                    return state;
            }
        }

        // Create store
        const store = Redux.createStore(plantReducer);

        // Header Component
        const Header = () => {
            const [cartCount, setCartCount] = React.useState(0);
            const [currentPage, setCurrentPage] = React.useState('landing');
            
            React.useEffect(() => {
                const unsubscribe = store.subscribe(() => {
                    const state = store.getState();
                    const count = state.cart.reduce((total, item) => total + item.quantity, 0);
                    setCartCount(count);
                });
                
                return () => unsubscribe();
            }, []);
            
            const handleNavigation = (page) => {
                setCurrentPage(page);
                // For demonstration, we'll use a simple approach to show different pages
                window.dispatchEvent(new CustomEvent('pageChange', { detail: page }));
            };
            
            return (
                <header>
                    <div className="logo">
                        <i className="fas fa-leaf"></i>
                        <span>GreenLeaf Plants</span>
                    </div>
                    <nav>
                        <ul>
                            <li>
                                <a href="#" onClick={(e) => { e.preventDefault(); handleNavigation('products'); }}>
                                    Products
                                </a>
                            </li>
                            <li>
                                <a href="#" onClick={(e) => { e.preventDefault(); handleNavigation('cart'); }}>
                                    Cart
                                </a>
                            </li>
                        </ul>
                    </nav>
                    <div className="cart-icon" onClick={() => handleNavigation('cart')}>
                        <i className="fas fa-shopping-cart"></i>
                        {cartCount > 0 && <span className="cart-count">{cartCount}</span>}
                    </div>
                </header>
            );
        };

        // Landing Page Component
        const LandingPage = () => {
            const handleGetStarted = () => {
                window.dispatchEvent(new CustomEvent('pageChange', { detail: 'products' }));
            };
            
            return (
                <div className="landing">
                    <h1>GreenLeaf Plants</h1>
                    <p>
                        Welcome to GreenLeaf Plants, your premier destination for beautiful, healthy houseplants. 
                        We're passionate about bringing nature indoors and helping you create your own green oasis. 
                        From low-maintenance succulents to stunning statement plants, we have something for every plant lover.
                    </p>
                    <button className="btn" onClick={handleGetStarted}>
                        Get Started <i className="fas fa-arrow-right"></i>
                    </button>
                </div>
            );
        };

        // Product Listing Component
        const ProductListing = () => {
            const [plants, setPlants] = React.useState(initialState.plants);
            const [selectedCategory, setSelectedCategory] = React.useState('All');
            const [addedItems, setAddedItems] = React.useState([]);
            
            const categories = ['All', ...new Set(plants.map(plant => plant.category))];
            
            const filteredPlants = selectedCategory === 'All' 
                ? plants 
                : plants.filter(plant => plant.category === selectedCategory);
            
            const handleAddToCart = (plant) => {
                store.dispatch(addToCart(plant));
                setAddedItems([...addedItems, plant.id]);
            };
            
            return (
                <div className="product-listing">
                    <h2>Our Plants</h2>
                    
                    <div className="categories">
                        {categories.map(category => (
                            <button
                                key={category}
                                className={`category-btn ${selectedCategory === category ? 'active' : ''}`}
                                onClick={() => setSelectedCategory(category)}
                            >
                                {category}
                            </button>
                        ))}
                    </div>
                    
                    <div className="products-grid">
                        {filteredPlants.map(plant => (
                            <div key={plant.id} className="product-card">
                                <div className="product-image">
                                    <img src={plant.image} alt={plant.name} />
                                </div>
                                <div className="product-info">
                                    <h3 className="product-name">{plant.name}</h3>
                                    <p className="product-price">${plant.price.toFixed(2)}</p>
                                    <button
                                        className="add-to-cart"
                                        onClick={() => handleAddToCart(plant)}
                                        disabled={addedItems.includes(plant.id)}
                                    >
                                        {addedItems.includes(plant.id) ? 'Added to Cart' : 'Add to Cart'}
                                    </button>
                                </div>
                            </div>
                        ))}
                    </div>
                </div>
            );
        };

        // Shopping Cart Component
        const ShoppingCart = () => {
            const [cartItems, setCartItems] = React.useState([]);
            
            React.useEffect(() => {
                const unsubscribe = store.subscribe(() => {
                    const state = store.getState();
                    setCartItems(state.cart);
                });
                
                // Initialize with current state
                const state = store.getState();
                setCartItems(state.cart);
                
                return () => unsubscribe();
            }, []);
            
            const handleIncrease = (plantId) => {
                store.dispatch(updateQuantity(plantId, 1));
            };
            
            const handleDecrease = (plantId) => {
                store.dispatch(updateQuantity(plantId, -1));
            };
            
            const handleRemove = (plantId) => {
                store.dispatch(removeFromCart(plantId));
            };
            
            const totalItems = cartItems.reduce((total, item) => total + item.quantity, 0);
            const totalCost = cartItems.reduce((total, item) => total + (item.price * item.quantity), 0);
            
            return (
                <div className="cart-page">
                    <h2>Shopping Cart</h2>
                    
                    <div className="cart-summary">
                        <div className="cart-totals">
                            <span>Total Items: <strong>{totalItems}</strong></span>
                            <span>Total Cost: <strong>${totalCost.toFixed(2)}</strong></span>
                        </div>
                    </div>
                    
                    <div className="cart-items">
                        {cartItems.length === 0 ? (
                            <p>Your cart is empty. Start shopping to add items!</p>
                        ) : (
                            cartItems.map(item => (
                                <div key={item.id} className="cart-item">
                                    <div className="cart-item-image">
                                        <img src={item.image} alt={item.name} />
                                    </div>
                                    <div className="cart-item-details">
                                        <h3 className="cart-item-name">{item.name}</h3>
                                        <p className="cart-item-price">${item.price.toFixed(2)} each</p>
                                    </div>
                                    <div className="cart-item-controls">
                                        <div className="quantity-control">
                                            <button className="quantity-btn" onClick={() => handleDecrease(item.id)}>-</button>
                                            <span className="quantity-value">{item.quantity}</span>
                                            <button className="quantity-btn" onClick={() => handleIncrease(item.id)}>+</button>
                                        </div>
                                        <button className="delete-btn" onClick={() => handleRemove(item.id)}>
                                            <i className="fas fa-trash"></i> Remove
                                        </button>
                                    </div>
                                </div>
                            ))
                        )}
                    </div>
                    
                    {cartItems.length > 0 && (
                        <div className="cart-actions">
                            <button className="btn" onClick={() => alert('Checkout functionality coming soon!')}>
                                Checkout
                            </button>
                            <a href="#" className="btn" onClick={(e) => {
                                e.preventDefault();
                                window.dispatchEvent(new CustomEvent('pageChange', { detail: 'products' }));
                            }}>
                                Continue Shopping
                            </a>
                        </div>
                    )}
                </div>
            );
        };

        // Main App Component
        const App = () => {
            const [currentPage, setCurrentPage] = React.useState('landing');
            
            React.useEffect(() => {
                const handlePageChange = (event) => {
                    setCurrentPage(event.detail);
                };
                
                window.addEventListener('pageChange', handlePageChange);
                
                return () => {
                    window.removeEventListener('pageChange', handlePageChange);
                };
            }, []);
            
            const renderPage = () => {
                switch (currentPage) {
                    case 'products':
                        return <ProductListing />;
                    case 'cart':
                        return <ShoppingCart />;
                    default:
                        return <LandingPage />;
                }
            };
            
            return (
                <div>
                    <Header />
                    {renderPage()}
                </div>
            );
        };

        // Render the app
        ReactDOM.render(<App />, document.getElementById('root'));
    </script>
</body>
</html>
