<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Order Form</title>
    <style>
        /* ======================================================= */
        /* সাধারণ ফরমের স্টাইল */
        /* ======================================================= */
        .order-form-container {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 20px auto;
            padding: 20px;
            border: 1px solid #0bb7ff;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            background-color: #EEEEEE;
        }

        .form-header {
            text-align: center;
            border-bottom: 2px solid #0bb7ff;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }

        .form-header h2 {
            margin: 0;
            color: #0bb7ff;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: black;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 10px;
            color: black;
            border: 1px solid #0bb7ff;
            border-radius: 4px;
            box-sizing: border-box;
            background-color: white;
        }
        
        /* ডেট ইনপুটকে মাঝখানে আনার জন্য */
        #orderDateInput {
            text-align: center; 
        }

        /* ড্রপডাউন ইনপুট ফিল্ডের স্টাইল */
        .searchable-dropdown-container {
            position: relative;
        }

        .searchable-dropdown-list {
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            z-index: 10;
            max-height: 200px;
            overflow-y: auto;
            border: 1px solid #ddd;
            border-top: none;
            background-color: white;
            display: none;
        }

        .searchable-dropdown-list div {
            padding: 10px;
            cursor: pointer;
            color: black;
            white-space: normal;
            word-wrap: break-word;
        }

        /* Drodown list colors */
        .searchable-dropdown-list div:nth-child(odd) {
            background-color: #f5c15b; /* Yellow-orange for odd items */
        }

        .searchable-dropdown-list div:nth-child(even) {
            background-color: #f0f0f0; /* Light gray for even items */
        }

        .searchable-dropdown-list div:hover {
            background-color: #8ad9ff; /* Light blue on hover */
        }

        /* টোটাল অ্যামাউন্ট ডিসপ্লে স্টাইল */
        .total-amount-display {
            display: flex;
            justify-content: space-between; 
            align-items: center; 
            padding: 5px 10px; 
            background-color: #d1ecf1; 
            border: 1px solid #bee5eb;
            border-radius: 4px;
            margin-bottom: 10px;
            font-weight: bold;
            color: #0c5460;
            flex-wrap: wrap; 
        }

        /* Total Amount Text Container */
        .total-amount-text {
            text-align: right;
            flex-grow: 1; 
            margin-left: 10px; 
            font-size: 14px; 
        }
        
        /* New container for the two left-aligned items (Download and Toggle) */
        .button-group-left {
            display: flex;
            align-items: center;
        }
        
        /* Download Button Style */
        .download-tp-button {
            padding: 10px 15px; 
            width: 100px; 
            margin-right: 15px; 
            background-color: #a4d4e0; 
            color: #0c5460; 
            font-size: 16px; 
            line-height: 1.2; 
            border: 1px solid #7cb9c9; 
            border-radius: 4px;
            cursor: pointer;
            transition: background-color 0.2s;
            font-weight: bold;
            white-space: nowrap; 
            display: flex;
            justify-content: center;
            align-items: center;
            height: 40px; 
            box-sizing: border-box;
        }
        
        .download-tp-button:hover {
            background-color: #7cb9c9; 
        }

        /* ======================================================= */
        /* টগল সুইচ স্টাইল */
        /* ======================================================= */
        
        .toggle-switch-container {
            display: flex;
            align-items: center;
            position: relative;
            z-index: 1; 
        }

        /* Hide the default checkbox */
        .price-toggle-checkbox {
            opacity: 0;
            width: 0;
            height: 0;
        }

        /* The switch track/slider */
        .toggle-slider {
            position: relative;
            cursor: pointer;
            width: 65px; 
            height: 30px; 
            background-color: #7cb9c9; /* TP (OFF) color */
            border: 2px solid #5d9aa7; 
            border-radius: 15px;
            transition: background-color 0.4s;
            box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.2), 0 1px 0 rgba(255, 255, 255, 0.1);
        }

        /* The switch knob/circle */
        .toggle-slider:before {
            position: absolute;
            content: "";
            height: 24px;
            width: 24px;
            left: 2px; 
            bottom: 1px; 
            background-color: #e0e0e0; 
            border-radius: 50%;
            transition: transform 0.4s;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.4), inset 0 1px 0 #fff;
        }

        /* Toggle text (TP) */
        .toggle-slider:after {
            content: "TP";
            position: absolute;
            color: white; 
            font-weight: bold;
            font-size: 12px;
            right: 8px; 
            top: 50%;
            transform: translateY(-50%);
            transition: opacity 0.4s;
            z-index: 2; 
        }
        
        /* Checked state (MRP / ON) */
        .price-toggle-checkbox:checked + .toggle-slider {
            background-color: #ff9800; /* MRP (ON) color */
            border: 2px solid #e68a00;
        }

        /* Move knob to ON (MRP) position */
        .price-toggle-checkbox:checked + .toggle-slider:before {
            transform: translateX(33px); 
            background-color: #ffe0b2; 
        }

        /* Change text to MRP in ON state */
        .price-toggle-checkbox:checked + .toggle-slider:after {
            content: "MRP";
            right: auto;
            left: 8px; 
            color: white;
        }
        
        /* Ensure MRP text is visible in ON state */
        .price-toggle-checkbox:checked + .toggle-slider:after {
            opacity: 1; 
        }
        
        /* Ensure TP text is visible in OFF state (redundant but safe) */
        .toggle-slider:after {
            opacity: 1; 
        }
        
        /* END: Toggle Switch Styles */
        /* ======================================================= */


        /* প্রোডাক্ট লিস্টের স্টাইল */
        .product-list {
            margin-top: 20px;
        }

        .product-list table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px; 
        }

        .product-list th,
        .product-list td {
            border: 1px solid #ddd;
            padding: 5px 8px; 
            text-align: left;
            color: black;
        }

        .product-list th {
            background-color: #f5c15b; 
            font-weight: bold;
            color: black;
        }

        .product-list td input[type="number"] {
            width: 50px; 
            padding: 3px; 
            color: black;
        }

        /* Product name label style */
        .product-list td label {
            font-size: 14px; 
            margin-left: 5px;
        }

        /* Common style for + and X buttons */
        .action-button {
            padding: 5px 10px; 
            margin-left: 5px;
            border: none;
            border-radius: 5px; 
            cursor: pointer;
            font-size: 14px; 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            box-sizing: border-box; 
            height: 30px; 
            width: 30px; 
        }

        /* Focus button style (Add Button) */
        .focus-button {
            background-color: #5cb85c; 
            color: white;
        }
        
        .focus-button:hover {
            background-color: #4cae4c; 
        }

        /* Delete button style */
        .delete-button {
            background-color: #ff8080; 
            color: white;
            font-size: 16px; 
            padding: 5px 8px; 
        }

        .delete-button:hover {
            background-color: #cc0000; 
        }
        
        /* Ensures alignment of quantity input and buttons */
        .product-list td:last-child {
            display: flex;
            align-items: center;
            white-space: nowrap; 
        }

        input[type="number"]::-webkit-inner-spin-button,
        input[type="number"]::-webkit-outer-spin-button {
            opacity: 1;
        }

        /* New style for search bar container to hold the Clean button */
        .search-input-group {
            display: flex;
            align-items: center;
        }

        /* Input within the search group takes most of the width */
        .search-input-group .searchable-dropdown-container {
            flex-grow: 1;
        }
        
        /* Search input width correction when Clean button is present */
        .search-input-group .searchable-dropdown-input {
            width: 100%; 
        }

        /* Style for the Clean button (MADE SMALLER) */
        .clean-button {
            padding: 5px 8px; 
            margin-left: 5px;
            background-color: #ffc107; 
            color: black;
            border: 1px solid #ff9800;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            height: 30px; 
            box-sizing: border-box;
            white-space: nowrap; 
            font-weight: bold;
        }

        .clean-button:hover {
            background-color: #e0a800;
        }


        /* ডাউনলোড বাটনের স্টাইল */
        .submit-btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin-top: 20px;
            background-color: #007bff; 
            color: white;
            font-size: 18px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .submit-btn:hover {
            background-color: #0056b3; 
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .submit-btn.download-animation,
        .download-tp-button.download-animation {
            animation: pulse 0.5s ease-in-out;
        }

        /* ======================================================= */
        /* পপআপ এবং অন্যান্য স্টাইল (UNCHANGED) */
        /* ======================================================= */
        :root {
            --success-popup-width: 300px;
            --success-popup-font-size: 18px;
            --success-popup-bg-color: #fff;
            --success-popup-text-color: #333;
            --success-popup-header-color: #03871d; 
        }
        .success-popup {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: var(--success-popup-width);
            background-color: var(--success-popup-bg-color);
            padding: 30px 40px;
            border-radius: 10px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
            z-index: 1000;
            text-align: center;
            font-family: Arial, sans-serif;
            display: none;
        }
        .success-popup h2 {
            color: var(--success-popup-header-color);
            font-size: var(--success-popup-font-size);
            margin-bottom: 10px;
        }
        .success-popup p {
            font-size: var(--success-popup-font-size);
            color: var(--success-popup-text-color);
            margin: 0;
        }
        .popup-heart {
            font-size: 3em;
            color: #ff5c5c; 
            animation: heartbeat 1s infinite;
        }
        @keyframes heartbeat {
            0% { transform: scale(1); }
            20% { transform: scale(1.1); }
            40% { transform: scale(1); }
            60% { transform: scale(1.1); }
            80% { transform: scale(1); }
            100% { transform: scale(1); }
        }

        :root {
            --salutation-popup-width: 350px; 
            --salutation-popup-height: 70px; 
            --salutation-popup-bg-color: #f0f8ff; 
            --salutation-popup-border-color: #000000; 
            --salutation-popup-border-size: 1px; 
            --salutation-popup-border-radius: 10px; 
            --salutation-popup-text-color: #32cd32; 
            --salutation-popup-font-size: 22px; 
            --salutation-popup-font-family: "Arial, sans-serif"; 
        }
        .salutation-popup {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: var(--salutation-popup-width);
            height: var(--salutation-popup-height);
            background-color: var(--salutation-popup-bg-color);
            border: var(--salutation-popup-border-size) solid var(--salutation-popup-border-color);
            border-radius: var(--salutation-popup-border-radius);
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            z-index: 1001;
            text-align: center;
            display: none;
            box-sizing: border-box;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .salutation-popup p {
            margin: 0;
            font-size: var(--salutation-popup-font-size);
            color: var(--salutation-popup-text-color);
            font-family: var(--salutation-popup-font-family);
            font-weight: regular;
        }

        #productListBody tr:nth-child(odd) {
            background-color: #8ad9ff; 
        }
        #productListBody tr:nth-child(even) {
            background-color: #f0f0f0; 
        }

        .developer-info {
            text-align: center;
            margin-top: 10px; 
            padding: 5px 15px; 
            border: 1px solid #000;
            border-radius: 5px;
            background-color: #fff;
            cursor: pointer;
            color: #000;
            font-size: 12px; 
            font-family: "Courier New", monospace;
            width: fit-content;
            margin-left: auto;
            margin-right: auto;
        }
        .developer-info h3 {
            display: none;
        }
        .developer-info p {
            margin: 0;
            line-height: 1.2;
        }

        #jpg-content {
            background-color: white;
            padding: 20px;
            font-family: Arial, sans-serif;
            box-sizing: border-box;
            position: absolute;
            left: -9999px;
            width: 500px;
            color: black;
            font-size: 16px; 
            padding-bottom: 0px;
        }

        #jpg-content h2 {
            text-align: center;
            color: #000;
            font-size: 24px; 
        }

        #jpg-content .info-section {
            margin-bottom: 20px;
        }

        #jpg-content .info-section h3 {
            border-bottom: 1px solid #000;
            padding-bottom: 5px;
            color: #000;
            font-size: 18px; 
        }

        #jpg-content table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            font-size: 16px; 
        }

        #jpg-content th,
        #jpg-content td {
            border: 1px solid #000;
            padding: 8px;
            text-align: left;
            color: #000;
        }

        #jpg-content th {
            background-color: #f2f2f2; 
            color: #000;
        }
        
        #jpgProductTable tfoot tr {
            font-weight: bold;
            background-color: #f5c15b; 
        }
        
        #jpgProductTable tfoot td:first-child {
            border-right: none; 
            border-top: 2px solid #000;
            text-align: right; 
            padding-right: 5px; 
        }
        #jpgProductTable tfoot td:last-child {
            border-left: none; 
            border-top: 2px solid #000;
            text-align: left; 
            padding-left: 5px; 
        }


        #jpg-content p {
            color: #000;
            font-size: 16px; 
            margin-bottom: 0; 
        }
        
        /* UPDATED: THANK YOU!! message color with lighter green and !important */
        .thank-you-message {
            text-align: center; 
            color: #28A745 !important; /* Lighter Green (Bootstrap Success Green) with !important */
            margin-top: 0px; 
            margin-bottom: 0px;
            font-weight: bold; 
        }

        .jpg-developer-info {
            text-align: right; 
            margin: 0; 
            padding: 0; 
            font-size: 10px; 
            color: #000;
            border-top: 1px solid #ccc;
            padding-top: 2px; 
            padding-bottom: 2px; 
            line-height: 1.2; 
        }
        
    </style>
</head>
<body>

    <div class="order-form-container">
        <div class="form-header">
            <h2 style="color: #03871d;">ORDER FORM</h2>
        </div>

        <form id="orderForm">
            <div class="form-group">
                <label for="orderDate">Select Date:</label>
                <input 
                    type="date" 
                    id="orderDateInput" 
                    name="orderDate" 
                    onchange="formatDate(this)"
                    required 
                />
                <input type="hidden" id="orderDate" name="formattedDate" pattern="\d{2}-\d{2}-\d{4}" />
            </div>

            <div class="form-group">
                <label for="employeeName">Employee Name:</label>
                <div class="search-input-group">
                    <div class="searchable-dropdown-container">
                        <input type="text" id="employeeNameInput" class="searchable-dropdown-input" placeholder="Search employee name..." required />
                        <div id="employeeNameList" class="searchable-dropdown-list"></div>
                    </div>
                    <button type="button" class="clean-button" onclick="cleanSearchBox('employeeNameInput', 'employeeNameList')">Clean</button>
                </div>
            </div>

            <div class="form-group">
                <label for="pharmacyName">Pharmacy Name:</label>
                <div class="search-input-group">
                    <div class="searchable-dropdown-container">
                        <input type="text" id="pharmacyNameInput" class="searchable-dropdown-input" placeholder="Search pharmacy name..." required />
                        <div id="pharmacyNameList" class="searchable-dropdown-list"></div>
                    </div>
                    <button type="button" class="clean-button" onclick="cleanSearchBox('pharmacyNameInput', 'pharmacyNameList')">Clean</button>
                </div>
            </div>

            <div class="form-group">
                <label for="productSearch">Search Product:</label>
                <div class="search-input-group">
                    <div class="searchable-dropdown-container">
                        <input type="text" id="productSearchInput" class="searchable-dropdown-input" placeholder="Search product name..." />
                        <div id="productSearchList" class="searchable-dropdown-list"></div>
                    </div>
                    <button type="button" class="clean-button" onclick="cleanSearchBox('productSearchInput', 'productSearchList')">Clean</button>
                </div>
            </div>
            
            <div class="total-amount-display">
                <div class="button-group-left">
                    <button type="button" class="download-tp-button" onclick="startDownloadProcess()">Download</button>
                    <div class="toggle-switch-container">
                        <input type="checkbox" id="priceModeCheckbox" class="price-toggle-checkbox" onclick="togglePriceMode()">
                        <label for="priceModeCheckbox" class="toggle-slider"></label>
                    </div>
                </div>
                <span class="total-amount-text">
                    <span id="priceModeLabel">Total Ordered Amount (TP):</span> <span id="totalAmountDisplay">0</span> TK
                </span>
            </div>
            <div class="product-list">
                <h3>Product List</h3>
                <table>
                    <thead>
                        <tr>
                            <th>Product</th>
                            <th>Quantity</th>
                        </tr>
                    </thead>
                    <tbody id="productListBody">
                    </tbody>
                </table>
            </div>

            <button type="submit" class="submit-btn">Download JPG</button>
        </form>
    </div>
    
    <div id="developerInfo" class="developer-info">
        <p>Developed by: Sabbir Ahmed | Copyright @2025</p>
    </div>

    <div id="successPopup" class="success-popup">
        <p class="popup-text"></p>
        <div class="popup-heart">❤️</div>
    </div>

    <div id="salutationPopup" class="salutation-popup">
        <p>আসসালামু আলাইকুম</p>
    </div>

    <div id="jpg-content">
        <h2 style="color: #03871d; text-align: center;">ORDER REPORT</h2>
        <div class="info-section">
            <h3>Form Information</h3>
            <p><strong>Date:</strong> <span id="jpgDate"></span></p>
            <p><strong>Employee Name:</strong> <span id="jpgEmployee"></span></p>
            <p><strong>Pharmacy Name:</strong> <span id="jpgPharmacy"></span></p>
        </div>
        <div class="info-section">
            <h3>Ordered Products</h3>
            <table id="jpgProductTable">
                <thead>
                    <tr>
                        <th>Product</th>
                        <th>Quantity</th>
                    </tr>
                </thead>
                <tbody>
                </tbody>
                <tfoot>
                    <tr>
                        <td id="jpgPriceModeLabel">Total Ordered Amount (TP):</td> 
                        <td id="jpgTotalAmount">0</td>
                    </tr>
                </tfoot>
            </table>
        </div>
        
        <hr style="margin-top: 5px; margin-bottom: 5px;"/>
        
        <p class="thank-you-message">
            THANK YOU!!
        </p>
        <h5 class="jpg-developer-info">
            Developed by: Sabbir Ahmed | Copyright @2025
        </h5>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>

    <script>
        // Global state remains the same
        let currentPriceMode = 'tp'; 

        // Product data remains the same
        const productData = {
            "Vita Thione Cream": { "tp": 1936, "mrp": 2200 },
            "Vita Thione Plus Gel": { "tp": 2200, "mrp": 2500 },
            "Biotin DS Shampoo (100 ML)": { "tp": 1232, "mrp": 1400 },
            "Biotin DS Shampoo (300 ML)": { "tp": 2200, "mrp": 2500 },
            "Niacide Cream": { "tp": 1672, "mrp": 1900 },
            "Niacide Gel": { "tp": 1496, "mrp": 1700 },
            "Derma-E Lotion": { "tp": 1320, "mrp": 1500 },
            "Derma Vitamin-C Searum": { "tp": 2024, "mrp": 2300 }, 
            "Sunlock SPF 50+ Cream": { "tp": 1584, "mrp": 1800 },
            "Sunlock SPF 30+ Gel": { "tp": 1408, "mrp": 1600 },
            "Derma Sunlock SPF 50+ Spray": { "tp": 1936, "mrp": 2200 },
            "Derma Koj Lotion": { "tp": 1408, "mrp": 1600 },
            "Clin Derm Gel": { "tp": 1232, "mrp": 1400 },
            "Minoximax Solution": { "tp": 2640, "mrp": 3000 },
            "DU'E Under Eye Roll On": { "tp": 1320, "mrp": 1500 }, 
            "D-Acnilite Foam": { "tp": 1144, "mrp": 1300 },
            "Acnelite Soap": { "tp": 528, "mrp": 600 },
            "Dermatar Soap": { "tp": 572, "mrp": 650 },
            "E-Scab Bar": { "tp": 616, "mrp": 700 },
            "Dermazole Bar": { "tp": 528, "mrp": 600 },
            "Derma Whitening Bar": { "tp": 704, "mrp": 800 },
            "Derma Cucumber Gel": { "tp": 792, "mrp": 900 },
            "Derma Heel Cream": { "tp": 704, "mrp": 800 },
            "Dermazole Cream": { "tp": 704, "mrp": 800 },
            "Dermatar Shampoo": { "tp": 880, "mrp": 1000 },
            "Derma Baby Soap": { "tp": 528, "mrp": 600 }, 
            "Acne Lucid Cream": { "tp": 1056, "mrp": 1200 },
            "Acne Lucid Serum": { "tp": 1760, "mrp": 2000 },
            "Derma-C Olive Oil": { "tp": 440, "mrp": 500 }, 
            "Derma Night Cream": { "tp": 1584, "mrp": 1800 },
            "N.vc Serum": { "tp": 1100, "mrp": 1250 },
            "Derma Baby Lotion": { "tp": 836, "mrp": 950 },
            "Dscar Gel": { "tp": 1188, "mrp": 1350 },
            "Glow-D Soap": { "tp": 704, "mrp": 800 },
         	"Derma Day Gel": { "tp": 1280, "mrp": 1455 },
        };

        const allProducts = Object.keys(productData);

        // Employee data remains the same
        const allEmployees = ['Foridul Islam -(Rangpur-1)', 'Golam Robbany Golam -(Rangpur-2)', 'Rasel Rana', 'Mukhlesar Rahman', 'Salman Farshi'];

        // Pharmacy data remains the same
        const allPharmacies = [
            'New Nabiyam Pharmacy (Rangpur)', 'Sujon Pha', 'New Zisa Pharmacy (Rangpur)', 'Zisa Pharmacy (Rangpur)', 'Zamzam Pharmacy', 'Fayaz Medicine', 'Milon Bazar & Departmental Store', 'Taher Surgical and Medicine', 'Star Pharma (Rangpur)', 'Star Pharma-2 (Rangpur)', 'MoonLight Pharmacy', 'Forid Medicine (Rangpur)', 'Np Drugs', 'Desh Pharma', 'Lubna Medicine', 'Pharmasia (Rangpur)', 'United Pharma & Surgical', 'Rangdhonu Pharmacy', 'Mayer Doa Pharmacy ( Rangpur)', 'Tamanna Pharmacy (Rangpur)', 'Janata Medicine & Surgical (Rangpur-2)', 'Bondhu Pharmacy (Rangpur)', 'Royal Drugs (Rangpur)', 'Central Medical Store ( Rangpur)', 'New Shopon Pharma (Rangpur)', 'Manha Pharma & Surgical','Jannat Pharmacy & Surgical', 'Aysha Pharmacy','Joynal Medicine ( Rangpur-02)', 'Dinajpur Pharmacy (Rangpur)', 'New Dinajpur Pharmacy (Rangpur)', 'Joldhaka Pharmacy ( Rangpur Medical More)', 'Hilar"s Pharmacy', 'Neha Pharmacy', 'Lazz Pharma-Rangpur', 'Mozidul Pharmacy ( Rangpur )',
        ];

        const productListBody = document.getElementById('productListBody');
        const productSearchInput = document.getElementById('productSearchInput');
        const pharmacyNameInput = document.getElementById('pharmacyNameInput'); 
        const employeeNameInput = document.getElementById('employeeNameInput'); 
        const orderDateInput = document.getElementById('orderDateInput'); 
        const formattedDateInput = document.getElementById('orderDate');
        const totalAmountDisplay = document.getElementById('totalAmountDisplay'); 
        const priceModeLabel = document.getElementById('priceModeLabel');
        const priceModeCheckbox = document.getElementById('priceModeCheckbox'); 
        
        // Store selected/checked products and their quantities globally
        const selectedProducts = {}; 

        /**
         * Calculates the total ordered amount based on currentPriceMode (TP or MRP).
         * @returns {number} The calculated total amount.
         */
        function calculateTotalAmount() {
            let totalAmount = 0;
            const priceKey = currentPriceMode; // 'tp' or 'mrp'
            
            for (const productName in selectedProducts) {
                const quantity = selectedProducts[productName];
                const price = productData[productName] ? productData[productName][priceKey] : 0; 
                totalAmount += quantity * price;
            }
            
            // Update the live display element
            totalAmountDisplay.innerText = totalAmount.toLocaleString('en-IN'); 
            return totalAmount;
        }
        
        /**
         * Toggles the current price mode between TP and MRP and recalculates.
         */
        function togglePriceMode() {
            // Check the state of the checkbox, not the currentPriceMode string
            const isChecked = priceModeCheckbox.checked;

            if (isChecked) {
                currentPriceMode = 'mrp';
                priceModeLabel.innerText = 'Total Ordered Amount (MRP):';
            } else {
                currentPriceMode = 'tp';
                priceModeLabel.innerText = 'Total Ordered Amount (TP):';
            }
            calculateTotalAmount(); // Recalculate and update display
        }
        window.togglePriceMode = togglePriceMode; // Expose globally

        /**
         * The core function to generate the JPG and trigger the download.
         */
        function executeDownload() {
            const submitBtn = document.querySelector('.submit-btn');
            const totalDisplayBtn = document.querySelector('.download-tp-button');

            // --- Validation Check: Check if any product is selected with a quantity > 0 ---
            const orderedProductCount = Object.keys(selectedProducts).length;
            if (orderedProductCount === 0) {
                 alert('Error: Please select at least one product and enter a quantity.');
                 productSearchInput.focus();
                 return; 
            }
            
            // --- Form Validation Check (Date, Employee, Pharmacy) ---
            if (!document.getElementById('orderForm').checkValidity()) {
                document.getElementById('orderForm').reportValidity();
                return;
            }


            submitBtn.classList.add('download-animation');
            totalDisplayBtn.classList.add('download-animation');


            const orderDate = formattedDateInput.value; 
            const employeeName = employeeNameInput.value; 
            const pharmacyName = pharmacyNameInput.value; 
            const finalTotalAmount = calculateTotalAmount(); 
            const modeLabel = currentPriceMode === 'tp' ? 'Total Ordered Amount (TP):' : 'Total Ordered Amount (MRP):';

            const successPopup = document.getElementById('successPopup');
            const successPopupText = successPopup.querySelector('.popup-text');
            successPopupText.innerHTML = `<h2>ধন্যবাদ, ${employeeName}</h2>`;
            successPopup.style.display = 'block';

            // Populate data for JPG download
            document.getElementById('jpgDate').innerText = orderDate;
            document.getElementById('jpgEmployee').innerText = employeeName;
            document.getElementById('jpgPharmacy').innerText = pharmacyName;
            
            // Update JPG total amount label and value
            document.getElementById('jpgPriceModeLabel').innerText = modeLabel;
            document.getElementById('jpgTotalAmount').innerText = finalTotalAmount.toLocaleString('en-IN') + ' TK';

            const jpgProductTableBody = document.getElementById('jpgProductTable').querySelector('tbody');
            jpgProductTableBody.innerHTML = '';

            let hasOrderedProduct = false;
            
            // Only iterate through selectedProducts to populate the JPG table
            for (const productName in selectedProducts) {
                const quantity = selectedProducts[productName];
                
                if (quantity && quantity > 0) {
                    hasOrderedProduct = true;
                    const newJpgRow = document.createElement('tr');
                    newJpgRow.innerHTML = `<td>${productName}</td><td>${quantity}</td>`;
                    jpgProductTableBody.appendChild(newJpgRow);
                }
            }

            if (!hasOrderedProduct) {
                const row = document.createElement('tr');
                row.innerHTML = `<td colspan="2" style="text-align:center; color: black;">No products ordered.</td>`;
                jpgProductTableBody.appendChild(row);
            }

            const element = document.getElementById('jpg-content');
            element.style.position = 'relative'; 

            html2canvas(element, { scale: 2 }).then(function (canvas) {
                const imgData = canvas.toDataURL('image/jpeg', 1.0);
                const link = document.createElement('a');
                link.href = imgData;
                link.download = `Order_Report_${pharmacyName.replace(/[^a-z0-9]/gi, '_')}_${orderDate}.jpg`;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);

                element.style.position = 'absolute'; 
                
                submitBtn.classList.remove('download-animation');
                totalDisplayBtn.classList.remove('download-animation');

                // Hide popup and reset form after a delay
                setTimeout(() => {
                    successPopup.style.display = 'none';
                    document.getElementById('orderForm').reset();
                    
                    // Clear the global map and re-populate rows
                    for (const key in selectedProducts) {
                        delete selectedProducts[key];
                    }
                    createAllProductRows(); 
                    
                    // Reset price mode to default 'tp' (OFF state)
                    currentPriceMode = 'tp';
                    priceModeLabel.innerText = 'Total Ordered Amount (TP):';
                    priceModeCheckbox.checked = false; // Set checkbox to OFF

                    calculateTotalAmount(); 
                    
                    const today = new Date();
                    const year = today.getFullYear();
                    const month = String(today.getMonth() + 1).padStart(2, '0');
                    const day = String(today.getDate()).padStart(2, '0');
                    const yyyymmdd = `${year}-${month}-${day}`;

                    orderDateInput.value = yyyymmdd;
                    formatDate(orderDateInput); 
                }, 3000);
            });
        }
        
        function startDownloadProcess() {
            executeDownload();
        }
        window.startDownloadProcess = startDownloadProcess;


        function formatDate(dateInput) {
            const dateValue = dateInput.value; 
            if (dateValue) {
                const [year, month, day] = dateValue.split('-');
                const formattedDate = `${day}-${month}-${year}`; 
                formattedDateInput.value = formattedDate; 
            } else {
                formattedDateInput.value = '';
            }
        }

        function initializeDropdown(inputElement, listElement, dataList) {
            inputElement.addEventListener('input', () => {
                const searchTerm = inputElement.value.toLowerCase();
                listElement.innerHTML = '';

                if (searchTerm.length > 0) {
                    listElement.style.display = 'block';
                    const filteredData = dataList.filter(item =>
                        item.toLowerCase().includes(searchTerm)
                    );

                    if (filteredData.length > 0) {
                        filteredData.forEach(item => {
                            const itemDiv = document.createElement('div');
                            itemDiv.innerText = item;
                            itemDiv.addEventListener('click', () => {
                                inputElement.value = item;
                                listElement.style.display = 'none';

                                if (inputElement.id === 'employeeNameInput') {
                                    pharmacyNameInput.focus();
                                } else if (inputElement.id === 'pharmacyNameInput') {
                                    productSearchInput.focus();
                                } else if (inputElement.id === 'productSearchInput') {
                                    const productCheckbox = document.querySelector(`input[data-product-name="${item}"]`);
                                    if (productCheckbox) {
                                        
                                        // If product is not already selected, select it and keep quantity empty
                                        if (!productCheckbox.checked) {
                                            productCheckbox.checked = true;
                                            
                                            // Keep quantity empty and DON'T add to selectedProducts yet
                                            const quantityInput = productCheckbox.closest('tr').querySelector('.quantity-input');
                                            quantityInput.value = '';
                                            delete selectedProducts[item]; // Ensure it's not in the total calculation until quantity is set
                                            calculateTotalAmount();
                                        }

                                        // Focus on the quantity input of the newly/already selected product
                                        const updatedQuantityInput = document.querySelector(`input[data-product-name="${item}"]`).closest('tr').querySelector('.quantity-input');
                                        updatedQuantityInput.focus();
                                        
                                        // Clear the product search box
                                        productSearchInput.value = ''; 
                                    }
                                }
                            });
                            listElement.appendChild(itemDiv);
                        });
                    } else {
                        listElement.style.display = 'none';
                    }
                } else {
                    listElement.style.display = 'none';
                }
            });

            inputElement.addEventListener('blur', () => {
                setTimeout(() => {
                    listElement.style.display = 'none';
                }, 200);
            });

            listElement.addEventListener('mousedown', (e) => {
                e.preventDefault(); 
            });
        }
        
        function deleteProductRow(deleteButton) {
            const row = deleteButton.closest('tr');
            if (row) {
                const checkbox = row.querySelector('.product-checkbox');
                const productName = checkbox.getAttribute('data-product-name');
                
                delete selectedProducts[productName];

                createAllProductRows(); 

                calculateTotalAmount(); 

                productSearchInput.focus();
            }
        }

        function cleanSearchBox(inputId, listId) {
            const inputElement = document.getElementById(inputId);
            const listElement = document.getElementById(listId);

            if (inputElement) {
                inputElement.value = '';
                if (listElement) {
                    listElement.style.display = 'none';
                }
                inputElement.focus();
            }
        }

        function createAllProductRows() {
            productListBody.innerHTML = '';
            
            allProducts.forEach(productName => {
                const quantity = selectedProducts[productName] || 0;
                // If a product is in the selectedProducts map, it means it has a quantity > 0.
                const isSelected = quantity > 0;
                
                const newRow = document.createElement('tr');
                newRow.innerHTML = `
                    <td>
                        <input type="checkbox" class="product-checkbox" data-product-name="${productName}" ${isSelected ? 'checked' : ''}>
                        <label>${productName}</label>
                    </td>
                    <td>
                        <input type="number" class="quantity-input" name="quantity" min="0" value="${quantity > 0 ? quantity : ''}">
                        <button type="button" class="action-button focus-button" onclick="focusSearchBox()">+</button>
                        <button type="button" class="action-button delete-button" onclick="deleteProductRow(this)">❌</button>
                    </td>
                `;
                
                const quantityInput = newRow.querySelector('.quantity-input');
                quantityInput.addEventListener('input', (event) => {
                    const newQuantity = parseInt(event.target.value) || 0;
                    const checkbox = newRow.querySelector('.product-checkbox');
                    
                    if (newQuantity > 0) {
                        selectedProducts[productName] = newQuantity;
                        checkbox.checked = true;
                    } else {
                        delete selectedProducts[productName];
                        event.target.value = ''; 
                        checkbox.checked = false;
                    }
                    calculateTotalAmount(); 
                });

                const checkbox = newRow.querySelector('.product-checkbox');
                checkbox.addEventListener('change', (event) => {
                    const isChecked = event.target.checked;
                    const quantityInput = newRow.querySelector('.quantity-input');
                    const quantity = parseInt(quantityInput.value) || 0;

                    if (isChecked) {
                        // Keep quantity input EMPTY if it was 0 or empty. Only check the box.
                        if (quantity === 0) {
                            quantityInput.value = '';
                            delete selectedProducts[productName]; // Ensure it is not counted in total 
                        }
                        // If quantity was > 0, the input and selectedProducts will retain the value.
                        
                        quantityInput.focus();

                    } else {
                        quantityInput.value = '';
                        delete selectedProducts[productName];
                    }
                    calculateTotalAmount(); 
                });

                productListBody.appendChild(newRow);
            });
        }


        function focusSearchBox() {
            productSearchInput.focus();
        }

        document.addEventListener('DOMContentLoaded', () => {
            initializeDropdown(employeeNameInput, document.getElementById('employeeNameList'), allEmployees);
            initializeDropdown(pharmacyNameInput, document.getElementById('pharmacyNameList'), allPharmacies);
            initializeDropdown(productSearchInput, document.getElementById('productSearchList'), allProducts);
            
            createAllProductRows();
            calculateTotalAmount(); 

            const today = new Date();
            const year = today.getFullYear();
            const month = String(today.getMonth() + 1).padStart(2, '0');
            const day = String(today.getDate()).padStart(2, '0');
            const yyyymmdd = `${year}-${month}-${day}`;
            
            orderDateInput.value = yyyymmdd; 
            formatDate(orderDateInput); 

            orderDateInput.focus();

            orderDateInput.addEventListener('change', () => {
                formatDate(orderDateInput); 
                employeeNameInput.focus();
            });

            const developerInfoBox = document.getElementById('developerInfo');
            const salutationPopup = document.getElementById('salutationPopup');

            setTimeout(() => {
                salutationPopup.style.display = 'flex';
                setTimeout(() => {
                    salutationPopup.style.display = 'none';
                }, 1000); 
            }, 500); 

            developerInfoBox.addEventListener('click', () => {
                salutationPopup.style.display = 'flex';
                setTimeout(() => {
                    salutationPopup.style.display = 'none';
                }, 3000); 
            });
        });

        document
            .getElementById('orderForm')
            .addEventListener('submit', function (event) {
                event.preventDefault();
                startDownloadProcess();
            });
    </script>
</body>
</html>
