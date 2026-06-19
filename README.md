<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Çetinkızı Kazanmak - Soru & Cevap Platformu</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            width: 100%;
            max-width: 600px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            color: #667eea;
            font-size: 28px;
            margin-bottom: 5px;
        }

        .header p {
            color: #999;
            font-size: 14px;
        }

        h2 { 
            color: #333; 
            margin-bottom: 20px;
            text-align: center;
        }

        .nav-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        label { 
            font-weight: 600; 
            display: block; 
            margin: 15px 0 8px;
            color: #333;
        }

        input[type="text"], 
        input[type="email"],
        input[type="password"], 
        textarea,
        select {
            width: 100%;
            padding: 12px;
            box-sizing: border-box;
            border: 2px solid #e0e0e0;
            border-radius: 6px;
            font-size: 14px;
            transition: border-color 0.3s;
            font-family: inherit;
        }

        input[type="text"]:focus, 
        input[type="email"]:focus,
        input[type="password"]:focus, 
        textarea:focus,
        select:focus {
            outline: none;
            border-color: #667eea;
        }

        textarea {
            resize: vertical;
            min-height: 80px;
        }

        button {
            background-color: #667eea;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: background-color 0.3s;
        }

        button:hover { 
            background-color: #5568d3; 
        }

        button.secondary {
            background-color: #6c757d;
        }

        button.secondary:hover {
            background-color: #5a6268;
        }

        button.danger {
            background-color: #e74c3c;
            padding: 8px 12px;
            font-size: 12px;
        }

        button.danger:hover {
            background-color: #c0392b;
        }

        button.success {
            background-color: #27ae60;
        }

        button.success:hover {
            background-color: #229954;
        }

        .submit-btn {
            width: 100%;
            margin-top: 20px;
        }

        .admin-panel {
            display: none;
        }

        .user-form {
            display: block;
        }

        .data-box {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
            margin-top: 15px;
            border-left: 5px solid #667eea;
            border: 2px solid #e0e0e0;
        }

        .data-box strong {
            color: #667eea;
        }

        .data-box small {
            color: #999;
            display: block;
            margin-top: 8px;
        }

        .admin-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
        }

        .stat-card h3 {
            font-size: 28px;
            margin-bottom: 5px;
        }

        .stat-card p {
            font-size: 12px;
            opacity: 0.9;
        }

        .search-section {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        .search-section input {
            flex: 1;
        }

        .btn-group {
            display: flex;
            gap: 8px;
            margin-top: 10px;
        }

        .btn-group button {
            flex: 1;
            margin-top: 0;
        }

        .empty-state {
            text-align: center;
            color: #999;
            padding: 40px 20px;
        }

        .success-message {
            background-color: #d4edda;
            color: #155724;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 20px;
            display: none;
        }

        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }

            .nav-buttons {
                flex-direction: column;
            }

            button {
                width: 100%;
            }

            .admin-stats {
                grid-template-columns: 1fr;
            }

            .header h1 {
                font-size: 22px;
            }
        }
    </style>
</head>
<body>

    <div class="container user-form" id="userForm">
        <div class="header">
            <h1>💰 Çetinkızı Kazanmak</h1>
            <p>Hedeflerine ulaşan insanların hikayelerini paylaş</p>
        </div>

        <div class="nav-buttons">
            <button class="secondary" style="flex: 1;" onclick="panelGoster(true)">👨‍💼 Patron Girişi</button>
        </div>

        <h2>📝 Kayıt Formu</h2>
        <div class="success-message" id="successMessage">✓ Form başarıyla gönderildi!</div>
        
        <form id="submissionForm">
            <label>👤 Adınız Soyadınız:</label>
            <input type="text" id="isim" required placeholder="Ahmet Yılmaz">

            <label>📧 Email Adresiniz:</label>
            <input type="email" id="email" required placeholder="ahmet@example.com">

            <label>🎯 Soru 1: En büyük gelecekteki hedefiniz nedir?</label>
            <textarea id="soru1" required placeholder="Cevabınız..."></textarea>

            <label>💪 Soru 2: Günlük çalışma disiplininizi nasıl sağlıyorsunuz?</label>
            <textarea id="soru2" required placeholder="Cevabınız..."></textarea>

            <label>💡 Soru 3: Başarıya ulaşmak için en önemli faktör nedir?</label>
            <textarea id="soru3" required placeholder="Cevabınız..."></textarea>

            <button type="submit" class="submit-btn success">✓ Formu Gönder</button>
        </form>
    </div>

    <div class="admin-panel" id="adminPanel">
        <div class="nav-buttons">
            <button class="danger" style="flex: 1;" onclick="panelGoster(false)">← Forma Geri Dön</button>
        </div>

        <h2>👨‍💼 Patron Pan*

