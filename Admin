<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prem Misthan Bhandar - Admin Login</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        :root {
            --primary: #e74c3c;
            --secondary: #f39c12;
            --dark: #2c3e50;
            --light: #ecf0f1;
            --success: #2ecc71;
            --warning: #f1c40f;
            --danger: #e74c3c;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: #333;
        }
        
        /* Login Page Styles */
        .login-container {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: var(--dark);
        }
        
        .login-box {
            background-color: white;
            border-radius: 10px;
            padding: 30px;
            width: 100%;
            max-width: 400px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            text-align: center;
        }
        
        .login-box h2 {
            margin-bottom: 20px;
            color: var(--dark);
        }
        
        .login-box img {
            width: 100px;
            height: 100px;
            margin-bottom: 20px;
            border-radius: 50%;
            object-fit: cover;
        }
        
        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }
        
        .input-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
            color: var(--dark);
        }
        
        .input-group input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
            outline: none;
            transition: all 0.3s ease;
        }
        
        .input-group input:focus {
            border-color: var(--primary);
        }
        
        .login-btn {
            width: 100%;
            padding: 12px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .login-btn:hover {
            background-color: #c0392b;
        }
        
        .error-message {
            color: var(--danger);
            margin-top: 10px;
            font-size: 14px;
            display: none;
        }
        
        /* Admin Dashboard Styles (hidden by default) */
        .admin-container {
            display: none;
            min-height: 100vh;
        }
        
        /* Rest of your existing admin dashboard styles */
        .sidebar {
            width: 250px;
            background-color: var(--dark);
            color: white;
            padding: 20px 0;
            transition: all 0.3s ease;
        }
        
        .sidebar-header {
            padding: 0 20px 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .sidebar-header h2 {
            display: flex;
            align-items: center;
            font-size: 20px;
        }
        
        .sidebar-header h2 i {
            margin-right: 10px;
            color: var(--secondary);
        }
        
        .sidebar-menu {
            padding: 20px 0;
        }
        
        .sidebar-menu h3 {
            padding: 0 20px;
            font-size: 14px;
            color: rgba(255, 255, 255, 0.5);
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .sidebar-menu ul {
            list-style: none;
        }
        
        .sidebar-menu li a {
            display: flex;
            align-items: center;
            padding: 12px 20px;
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            transition: all 0.3s ease;
        }
        
        .sidebar-menu li a:hover,
        .sidebar-menu li a.active {
            background-color: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .sidebar-menu li a i {
            margin-right: 10px;
            width: 20px;
            text-align: center;
        }
        
        /* Main Content */
        .main-content {
            flex: 1;
            padding: 20px;
            background-color: #f5f7fa;
        }
        
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 20px;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .header h1 {
            font-size: 24px;
            color: var(--dark);
        }
        
        .user-info {
            display: flex;
            align-items: center;
        }
        
        .user-info img {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            margin-right: 10px;
        }
        
        .user-details h4 {
            font-size: 14px;
            margin-bottom: 2px;
        }
        
        .user-details p {
            font-size: 12px;
            color: #777;
        }
        
        /* Cards */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .card {
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .card-icon {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            color: white;
        }
        
        .card-icon.orders {
            background-color: #3498db;
        }
        
        .card-icon.revenue {
            background-color: #2ecc71;
        }
        
        .card-icon.pending {
            background-color: #f39c12;
        }
        
        .card-icon.completed {
            background-color: #9b59b6;
        }
        
        .card-title {
            font-size: 14px;
            color: #777;
        }
        
        .card-value {
            font-size: 24px;
            font-weight: 600;
            margin: 5px 0;
        }
        
        .card-change {
            font-size: 12px;
            color: #2ecc71;
        }
        
        .card-change.negative {
            color: #e74c3c;
        }
        
        /* Orders Table */
        .orders-section {
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
        }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .section-header h2 {
            font-size: 18px;
            color: var(--dark);
        }
        
        .search-bar {
            position: relative;
        }
        
        .search-bar input {
            padding: 8px 15px 8px 35px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
            outline: none;
            transition: all 0.3s ease;
        }
        
        .search-bar input:focus {
            border-color: var(--primary);
        }
        
        .search-bar i {
            position: absolute;
            left: 10px;
            top: 50%;
            transform: translateY(-50%);
            color: #777;
        }
        
        .table-responsive {
            overflow-x: auto;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
        }
        
        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }
        
        th {
            font-weight: 500;
            color: #777;
            font-size: 14px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        
        td {
            font-size: 14px;
        }
        
        .status {
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 500;
        }
        
        .status.pending {
            background-color: #fff3cd;
            color: #856404;
        }
        
        .status.completed {
            background-color: #d4edda;
            color: #155724;
        }
        
        .status.processing {
            background-color: #cce5ff;
            color: #004085;
        }
        
        .status.cancelled {
            background-color: #f8d7da;
            color: #721c24;
        }
        
        .status.advance-paid {
            background-color: #e2e3e5;
            color: #383d41;
        }
        
        .action-btn {
            padding: 5px 10px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s ease;
        }
        
        .action-btn.view {
            background-color: var(--primary);
            color: white;
        }
        
        .action-btn.edit {
            background-color: var(--secondary);
            color: white;
        }
        
        .action-btn.delete {
            background-color: var(--danger);
            color: white;
        }
        
        .action-btn:hover {
            opacity: 0.8;
        }
        
        /* Order Detail Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(0, 0, 0, 0.5);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s ease;
        }
        
        .modal-overlay.active {
            opacity: 1;
            visibility: visible;
        }
        
        .modal {
            background-color: white;
            border-radius: 10px;
            width: 90%;
            max-width: 800px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            transform: translateY(-20px);
            transition: all 0.3s ease;
        }
        
        .modal-overlay.active .modal {
            transform: translateY(0);
        }
        
        .modal-header {
            padding: 20px;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .modal-header h3 {
            font-size: 18px;
            color: var(--dark);
        }
        
        .close-modal {
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            color: #777;
        }
        
        .modal-body {
            padding: 20px;
        }
        
        .order-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 20px;
        }
        
        .order-info, .customer-info {
            background-color: #f9f9f9;
            padding: 15px;
            border-radius: 5px;
        }
        
        .order-info h4, .customer-info h4 {
            margin-bottom: 15px;
            font-size: 16px;
            color: var(--dark);
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }
        
        .info-item {
            display: flex;
            margin-bottom: 10px;
        }
        
        .info-item:last-child {
            margin-bottom: 0;
        }
        
        .info-label {
            width: 120px;
            font-weight: 500;
            color: #777;
        }
        
        .info-value {
            flex: 1;
        }
        
        .order-items {
            margin-top: 20px;
        }
        
        .order-items h4 {
            margin-bottom: 15px;
            font-size: 16px;
            color: var(--dark);
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }
        
        .order-item {
            display: flex;
            padding: 10px 0;
            border-bottom: 1px solid #eee;
        }
        
        .order-item:last-child {
            border-bottom: none;
        }
        
        .item-image {
            width: 60px;
            height: 60px;
            border-radius: 5px;
            overflow: hidden;
            margin-right: 15px;
        }
        
        .item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .item-details {
            flex: 1;
        }
        
        .item-name {
            font-weight: 500;
            margin-bottom: 5px;
        }
        
        .item-price {
            color: #777;
            font-size: 14px;
        }
        
        .item-quantity {
            width: 80px;
            text-align: right;
        }
        
        .order-summary {
            margin-top: 20px;
            background-color: #f9f9f9;
            padding: 15px;
            border-radius: 5px;
        }
        
        .summary-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
        }
        
        .summary-item:last-child {
            margin-bottom: 0;
            padding-top: 10px;
            border-top: 1px solid #eee;
            font-weight: 600;
        }
        
        .modal-footer {
            padding: 15px 20px;
            border-top: 1px solid #eee;
            display: flex;
            justify-content: flex-end;
            gap: 10px;
        }
        
        .btn {
            padding: 8px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s ease;
        }
        
        .btn-secondary {
            background-color: #6c757d;
            color: white;
        }
        
        .btn-primary {
            background-color: var(--primary);
            color: white;
        }
        
        .btn-success {
            background-color: var(--success);
            color: white;
        }
        
        .btn-warning {
            background-color: var(--warning);
            color: white;
        }
        
        .btn-danger {
            background-color: var(--danger);
            color: white;
        }
        
        .btn:hover {
            opacity: 0.9;
        }
        
        /* Responsive */
        @media (max-width: 992px) {
            .sidebar {
                width: 80px;
                overflow: hidden;
            }
            
            .sidebar-header h2 span,
            .sidebar-menu h3,
            .sidebar-menu li a span {
                display: none;
            }
            
            .sidebar-menu li a {
                justify-content: center;
                padding: 12px 0;
            }
            
            .sidebar-menu li a i {
                margin-right: 0;
                font-size: 18px;
            }
        }
        
        @media (max-width: 768px) {
            .admin-container {
                flex-direction: column;
            }
            
            .sidebar {
                width: 100%;
                height: auto;
                padding: 10px 0;
            }
            
            .sidebar-header {
                padding: 0 15px 10px;
                display: flex;
                justify-content: space-between;
                align-items: center;
            }
            
            .sidebar-header h2 span {
                display: inline;
            }
            
            .sidebar-menu {
                display: none;
                padding: 10px 0;
            }
            
            .sidebar-menu.active {
                display: block;
            }
            
            .sidebar-menu ul {
                display: flex;
                flex-wrap: wrap;
            }
            
            .sidebar-menu li {
                flex: 1 0 50%;
            }
            
            .sidebar-menu li a {
                justify-content: flex-start;
                padding: 10px 15px;
            }
            
            .sidebar-menu li a span {
                display: inline;
            }
            
            .sidebar-menu h3 {
                padding: 0 15px;
            }
            
            .main-content {
                padding: 15px;
            }
            
            .cards {
                grid-template-columns: 1fr 1fr;
            }
            
            .order-details {
                grid-template-columns: 1fr;
            }
            
            .modal {
                width: 95%;
            }
        }
        
        @media (max-width: 576px) {
            .cards {
                grid-template-columns: 1fr;
            }
            
            .section-header {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .search-bar {
                margin-top: 10px;
                width: 100%;
            }
            
            .search-bar input {
                width: 100%;
            }
            
            .sidebar-menu li {
                flex: 1 0 100%;
            }
            
            .login-box {
                padding: 20px;
                margin: 0 15px;
            }
        }
    </style>
</head>
<body>
    <!-- Login Page -->
    <div class="login-container" id="loginContainer">
        <div class="login-box">
            <img src="https://via.placeholder.com/100" alt="Prem Misthan Bhandar Logo">
            <h2>Admin Login</h2>
            <form id="loginForm">
                <div class="input-group">
                    <label for="password">Password</label>
                    <input type="password" id="password" placeholder="Enter password" required>
                </div>
                <button type="submit" class="login-btn">Login</button>
                <div class="error-message" id="errorMessage">Incorrect password. Please try again.</div>
            </form>
        </div>
    </div>
    
    <!-- Admin Dashboard (hidden by default) -->
    <div class="admin-container" id="adminContainer">
        <!-- Sidebar -->
        <div class="sidebar">
            <div class="sidebar-header">
                <h2>
                    <i class="fas fa-utensils"></i>
                    <span>Prem Misthan Bhandar</span>
                </h2>
            </div>
            
            <div class="sidebar-menu">
                <h3>Main</h3>
                <ul>
                    <li><a href="#" class="active"><i class="fas fa-tachometer-alt"></i><span>Dashboard</span></a></li>
                    <li><a href="#"><i class="fas fa-shopping-cart"></i><span>Orders</span></a></li>
                    <li><a href="#"><i class="fas fa-box"></i><span>Products</span></a></li>
                    <li><a href="#"><i class="fas fa-users"></i><span>Customers</span></a></li>
                </ul>
                
                <h3>Settings</h3>
                <ul>
                    <li><a href="#"><i class="fas fa-cog"></i><span>Settings</span></a></li>
                    <li><a href="#" id="logoutBtn"><i class="fas fa-sign-out-alt"></i><span>Logout</span></a></li>
                </ul>
            </div>
        </div>
        
        <!-- Main Content -->
        <div class="main-content">
            <div class="header">
                <h1>Dashboard</h1>
                
                <div class="user-info">
                    <img src="https://randomuser.me/api/portraits/men/41.jpg" alt="Admin">
                    <div class="user-details">
                        <h4>Admin User</h4>
                        <p>Super Admin</p>
                    </div>
                </div>
            </div>
            
            <!-- Cards -->
            <div class="cards">
                <div class="card">
                    <div class="card-header">
                        <div>
                            <div class="card-title">Total Orders</div>
                            <div class="card-value" id="totalOrders">0</div>
                            <div class="card-change">+2.5% from last week</div>
                        </div>
                        <div class="card-icon orders">
                            <i class="fas fa-shopping-cart"></i>
                        </div>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <div>
                            <div class="card-title">Total Revenue</div>
                            <div class="card-value" id="totalRevenue">₹0</div>
                            <div class="card-change">+12.5% from last week</div>
                        </div>
                        <div class="card-icon revenue">
                            <i class="fas fa-rupee-sign"></i>
                        </div>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <div>
                            <div class="card-title">Pending Orders</div>
                            <div class="card-value" id="pendingOrders">0</div>
                            <div class="card-change negative">-5.5% from last week</div>
                        </div>
                        <div class="card-icon pending">
                            <i class="fas fa-clock"></i>
                        </div>
                    </div>
                </div>
                
                <div class="card">
                    <div class="card-header">
                        <div>
                            <div class="card-title">Completed Orders</div>
                            <div class="card-value" id="completedOrders">0</div>
                            <div class="card-change">+8.5% from last week</div>
                        </div>
                        <div class="card-icon completed">
                            <i class="fas fa-check-circle"></i>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Recent Orders -->
            <div class="orders-section">
                <div class="section-header">
                    <h2>Recent Orders</h2>
                    <div class="search-bar">
                        <i class="fas fa-search"></i>
                        <input type="text" placeholder="Search orders..." id="orderSearch">
                    </div>
                </div>
                
                <div class="table-responsive">
                    <table>
                        <thead>
                            <tr>
                                <th>Order ID</th>
                                <th>Customer</th>
                                <th>Date</th>
                                <th>Amount</th>
                                <th>Status</th>
                                <th>Actions</th>
                            </tr>
                        </thead>
                        <tbody id="ordersTableBody">
                            <!-- Orders will be loaded here -->
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Order Detail Modal -->
    <div class="modal-overlay" id="orderModal">
        <div class="modal">
            <div class="modal-header">
                <h3>Order Details</h3>
                <button class="close-modal" id="closeModal">&times;</button>
            </div>
            
            <div class="modal-body">
                <div class="order-details">
                    <div class="order-info">
                        <h4>Order Information</h4>
                        <div class="info-item">
                            <div class="info-label">Order ID:</div>
                            <div class="info-value" id="modalOrderId">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Date:</div>
                            <div class="info-value" id="modalOrderDate">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Status:</div>
                            <div class="info-value" id="modalOrderStatus">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Payment:</div>
                            <div class="info-value" id="modalPaymentMethod">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Delivery:</div>
                            <div class="info-value" id="modalDeliveryMethod">-</div>
                        </div>
                    </div>
                    
                    <div class="customer-info">
                        <h4>Customer Information</h4>
                        <div class="info-item">
                            <div class="info-label">Name:</div>
                            <div class="info-value" id="modalCustomerName">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Phone:</div>
                            <div class="info-value" id="modalCustomerPhone">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Address:</div>
                            <div class="info-value" id="modalCustomerAddress">-</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Pincode:</div>
                            <div class="info-value" id="modalCustomerPincode">-</div>
                        </div>
                    </div>
                </div>
                
                <div class="order-items">
                    <h4>Order Items</h4>
                    <div id="orderItemsList">
                        <!-- Order items will be loaded here -->
                    </div>
                </div>
                
                <div class="order-summary">
                    <div class="summary-item">
                        <span>Subtotal:</span>
                        <span id="modalSubtotal">₹0</span>
                    </div>
                    <div class="summary-item">
                        <span>Delivery Fee:</span>
                        <span id="modalDeliveryFee">₹0</span>
                    </div>
                    <div class="summary-item">
                        <span>Total:</span>
                        <span id="modalTotal">₹0</span>
                    </div>
                </div>
            </div>
            
            <div class="modal-footer">
                <button class="btn btn-secondary" id="cancelOrderBtn">Cancel Order</button>
                <button class="btn btn-warning" id="processingOrderBtn">Processing</button>
                <button class="btn btn-success" id="completeOrderBtn">Complete Order</button>
            </div>
        </div>
    </div>
    
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-database.js"></script>
    <script>
        // Initialize Firebase with your config
        const firebaseConfig = {
            apiKey: "AIzaSyD4v5hHv6b9Z5Q3Q3Q3Q3Q3Q3Q3Q3Q3Q3Q",
            authDomain: "prem-misthan-bhandar-fc061.firebaseapp.com",
            databaseURL: "https://prem-misthan-bhandar-fc061-default-rtdb.firebaseio.com",
            projectId: "prem-misthan-bhandar-fc061",
            storageBucket: "prem-misthan-bhandar-fc061.appspot.com",
            messagingSenderId: "123456789012",
            appId: "1:123456789012:web:3Q3Q3Q3Q3Q3Q3Q3Q3Q3Q"
        };
        
        firebase.initializeApp(firebaseConfig);
        const database = firebase.database();
        
        // DOM Elements
        const loginContainer = document.getElementById('loginContainer');
        const adminContainer = document.getElementById('adminContainer');
        const loginForm = document.getElementById('loginForm');
        const passwordInput = document.getElementById('password');
        const errorMessage = document.getElementById('errorMessage');
        const logoutBtn = document.getElementById('logoutBtn');
        
        const ordersTableBody = document.getElementById('ordersTableBody');
        const orderModal = document.getElementById('orderModal');
        const closeModal = document.getElementById('closeModal');
        const orderSearch = document.getElementById('orderSearch');
        
        // Stats elements
        const totalOrdersElement = document.getElementById('totalOrders');
        const totalRevenueElement = document.getElementById('totalRevenue');
        const pendingOrdersElement = document.getElementById('pendingOrders');
        const completedOrdersElement = document.getElementById('completedOrders');
        
        // Modal elements
        const modalOrderId = document.getElementById('modalOrderId');
        const modalOrderDate = document.getElementById('modalOrderDate');
        const modalOrderStatus = document.getElementById('modalOrderStatus');
        const modalPaymentMethod = document.getElementById('modalPaymentMethod');
        const modalDeliveryMethod = document.getElementById('modalDeliveryMethod');
        const modalCustomerName = document.getElementById('modalCustomerName');
        const modalCustomerPhone = document.getElementById('modalCustomerPhone');
        const modalCustomerAddress = document.getElementById('modalCustomerAddress');
        const modalCustomerPincode = document.getElementById('modalCustomerPincode');
        const orderItemsList = document.getElementById('orderItemsList');
        const modalSubtotal = document.getElementById('modalSubtotal');
        const modalDeliveryFee = document.getElementById('modalDeliveryFee');
        const modalTotal = document.getElementById('modalTotal');
        
        // Action buttons
        const cancelOrderBtn = document.getElementById('cancelOrderBtn');
        const processingOrderBtn = document.getElementById('processingOrderBtn');
        const completeOrderBtn = document.getElementById('completeOrderBtn');
        
        // Variables
        let orders = [];
        let currentOrderId = null;
        
        // Correct password
        const CORRECT_PASSWORD = "Roushanraj*rRR";
        
        // Check if user is already logged in
        if (localStorage.getItem('adminLoggedIn') === 'true') {
            loginContainer.style.display = 'none';
            adminContainer.style.display = 'flex';
            fetchOrders();
        }
        
        // Login form submission
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const password = passwordInput.value.trim();
            
            if (password === CORRECT_PASSWORD) {
                // Correct password
                errorMessage.style.display = 'none';
                localStorage.setItem('adminLoggedIn', 'true');
                loginContainer.style.display = 'none';
                adminContainer.style.display = 'flex';
                fetchOrders();
            } else {
                // Incorrect password
                errorMessage.style.display = 'block';
                passwordInput.value = '';
                passwordInput.focus();
            }
        });
        
        // Logout functionality
        logoutBtn.addEventListener('click', (e) => {
            e.preventDefault();
            localStorage.removeItem('adminLoggedIn');
            adminContainer.style.display = 'none';
            loginContainer.style.display = 'flex';
            passwordInput.value = '';
        });
        
        // Fetch orders from Firebase
        function fetchOrders() {
            database.ref('orders').on('value', (snapshot) => {
                orders = [];
                let totalOrders = 0;
                let totalRevenue = 0;
                let pendingOrders = 0;
                let completedOrders = 0;
                
                snapshot.forEach((childSnapshot) => {
                    const order = childSnapshot.val();
                    order.id = childSnapshot.key;
                    orders.push(order);
                    
                    // Calculate stats
                    totalOrders++;
                    totalRevenue += order.total;
                    
                    if (order.status === 'pending' || order.status === 'advance paid' || order.status === 'processing') {
                        pendingOrders++;
                    } else if (order.status === 'completed') {
                        completedOrders++;
                    }
                });
                
                // Update stats
                totalOrdersElement.textContent = totalOrders;
                totalRevenueElement.textContent = `₹${totalRevenue.toFixed(2)}`;
                pendingOrdersElement.textContent = pendingOrders;
                completedOrdersElement.textContent = completedOrders;
                
                // Sort orders by timestamp (newest first)
                orders.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));
                
                // Display orders
                displayOrders(orders);
            });
        }
        
        // Display orders in table
        function displayOrders(ordersToDisplay) {
            ordersTableBody.innerHTML = '';
            
            if (ordersToDisplay.length === 0) {
                ordersTableBody.innerHTML = `
                    <tr>
                        <td colspan="6" style="text-align: center;">No orders found</td>
                    </tr>
                `;
                return;
            }
            
            ordersToDisplay.forEach((order) => {
                const row = document.createElement('tr');
                
                // Format date
                const orderDate = new Date(order.timestamp);
                const formattedDate = `${orderDate.getDate()}/${orderDate.getMonth() + 1}/${orderDate.getFullYear()} ${orderDate.getHours()}:${orderDate.getMinutes().toString().padStart(2, '0')}`;
                
                // Status class
                let statusClass = '';
                if (order.status === 'pending') {
                    statusClass = 'pending';
                } else if (order.status === 'completed') {
                    statusClass = 'completed';
                } else if (order.status === 'processing') {
                    statusClass = 'processing';
                } else if (order.status === 'cancelled') {
                    statusClass = 'cancelled';
                } else if (order.status === 'advance paid') {
                    statusClass = 'advance-paid';
                }
                
                row.innerHTML = `
                    <td>${order.id.substring(0, 8)}...</td>
                    <td>${order.customer.name}</td>
                    <td>${formattedDate}</td>
                    <td>₹${order.total.toFixed(2)}</td>
                    <td><span class="status ${statusClass}">${order.status}</span></td>
                    <td>
                        <button class="action-btn view" data-id="${order.id}">View</button>
                    </td>
                `;
                
                ordersTableBody.appendChild(row);
            });
            
            // Add event listeners to view buttons
            document.querySelectorAll('.action-btn.view').forEach(button => {
                button.addEventListener('click', () => {
                    const orderId = button.dataset.id;
                    showOrderDetails(orderId);
                });
            });
        }
        
        // Show order details in modal
        function showOrderDetails(orderId) {
            const order = orders.find(o => o.id === orderId);
            if (!order) return;
            
            currentOrderId = orderId;
            
            // Set order info
            modalOrderId.textContent = orderId;
            
            const orderDate = new Date(order.timestamp);
            modalOrderDate.textContent = orderDate.toLocaleString();
            
            modalOrderStatus.textContent = order.status;
            modalPaymentMethod.textContent = order.payment;
            modalDeliveryMethod.textContent = order.delivery === 'home' ? 'Home Delivery' : 'Self Pickup';
            
            // Set customer info
            modalCustomerName.textContent = order.customer.name;
            modalCustomerPhone.textContent = order.customer.phone;
            modalCustomerAddress.textContent = order.customer.address;
            modalCustomerPincode.textContent = order.customer.pincode;
            
            // Set order items
            orderItemsList.innerHTML = '';
            order.items.forEach(item => {
                const orderItem = document.createElement('div');
                orderItem.className = 'order-item';
                orderItem.innerHTML = `
                    <div class="item-image">
                        <img src="${item.image}" alt="${item.title}">
                    </div>
                    <div class="item-details">
                        <div class="item-name">${item.title}</div>
                        <div class="item-price">₹${item.price.toFixed(2)}</div>
                    </div>
                    <div class="item-quantity">x${item.quantity}</div>
                `;
                orderItemsList.appendChild(orderItem);
            });
            
            // Set order summary
            modalSubtotal.textContent = `₹${order.subtotal.toFixed(2)}`;
            modalDeliveryFee.textContent = order.deliveryFee === 0 ? 'FREE' : `₹${order.deliveryFee.toFixed(2)}`;
            modalTotal.textContent = `₹${order.total.toFixed(2)}`;
            
            // Show appropriate buttons based on status
            cancelOrderBtn.style.display = 'inline-block';
            processingOrderBtn.style.display = 'inline-block';
            completeOrderBtn.style.display = 'inline-block';
            
            if (order.status === 'completed' || order.status === 'cancelled') {
                cancelOrderBtn.style.display = 'none';
                processingOrderBtn.style.display = 'none';
                completeOrderBtn.style.display = 'none';
            } else if (order.status === 'processing') {
                cancelOrderBtn.style.display = 'inline-block';
                processingOrderBtn.style.display = 'none';
                completeOrderBtn.style.display = 'inline-block';
            }
            
            // Show modal
            orderModal.classList.add('active');
        }
        
        // Update order status
        function updateOrderStatus(status) {
            if (!currentOrderId) return;
            
            database.ref('orders/' + currentOrderId).update({
                status: status
            }).then(() => {
                alert('Order status updated successfully');
                orderModal.classList.remove('active');
            }).catch((error) => {
                alert('Error updating order: ' + error.message);
            });
        }
        
        // Search orders
        orderSearch.addEventListener('input', () => {
            const searchTerm = orderSearch.value.toLowerCase();
            
            if (searchTerm === '') {
                displayOrders(orders);
                return;
            }
            
            const filteredOrders = orders.filter(order => {
                return (
                    order.id.toLowerCase().includes(searchTerm) ||
                    order.customer.name.toLowerCase().includes(searchTerm) ||
                    order.customer.phone.toLowerCase().includes(searchTerm) ||
                    order.status.toLowerCase().includes(searchTerm)
                );
            });
            
            displayOrders(filteredOrders);
        });
        
        // Event listeners
        closeModal.addEventListener('click', () => {
            orderModal.classList.remove('active');
        });
        
        cancelOrderBtn.addEventListener('click', () => {
            if (confirm('Are you sure you want to cancel this order?')) {
                updateOrderStatus('cancelled');
            }
        });
        
        processingOrderBtn.addEventListener('click', () => {
            updateOrderStatus('processing');
        });
        
        completeOrderBtn.addEventListener('click', () => {
            updateOrderStatus('completed');
        });
    </script>
</body>
</html>
