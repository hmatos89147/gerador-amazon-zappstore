<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Gerador Amazon">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#21808d">
    <title>🚀 Gerador Amazon</title>
    <link rel="manifest" href="manifest.json">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #fcfcf9;
            color: #13343b;
            padding: 0;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        .header {
            background: #21808d;
            color: white;
            padding: 16px;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .header h1 {
            font-size: 18px;
            font-weight: 600;
        }

        .container {
            padding: 16px;
            max-width: 600px;
            margin: 0 auto;
        }

        .info {
            background: rgba(33,128,141,0.1);
            color: #21808d;
            padding: 12px;
            border-radius: 8px;
            font-size: 13px;
            margin-bottom: 20px;
            border: 1px solid rgba(33,128,141,0.2);
        }

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            font-size: 14px;
            color: #13343b;
        }

        input[type="text"],
        input[type="file"] {
            width: 100%;
            padding: 14px;
            border: 1px solid rgba(94,82,64,0.2);
            border-radius: 8px;
            font-size: 16px;
            background: white;
        }

        input[type="text"]:focus {
            outline: none;
            border-color: #21808d;
            box-shadow: 0 0 0 3px rgba(33,128,141,0.1);
        }

        input[type="file"] {
            padding: 12px;
        }

        small {
            display: block;
            color: #626c71;
            font-size: 12px;
            margin-top: 4px;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 20px;
        }

        .btn {
            padding: 16px;
            border: none;
            border-radius: 8px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: transform 0.1s;
            touch-action: manipulation;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-whatsapp { background: #25d366; }
        .btn-status { background: #128c7e; }
        .btn-instagram { background: #e4405f; }
        .btn-telegram { background: #0088cc; }
        .btn-copy { background: #21808d; width: 100%; margin-top: 12px; }

        .result {
            display: none;
            margin-top: 20px;
            background: white;
            border-radius: 12px;
            padding: 16px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }

        .result.show {
            display: block;
        }

        .result img {
            max-width: 100%;
            border-radius: 8px;
            margin: 10px 0;
            display: none;
        }

        .result img.show {
            display: block;
        }

        .ad-text {
            background: #f5f5f5;
            padding: 14px;
            border-radius: 8px;
            white-space: pre-wrap;
            font-size: 13px;
            line-height: 1.7;
            margin: 10px 0;
            word-wrap: break-word;
        }

        .toast {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: #13343b;
            color: white;
            padding: 12px 24px;
            border-radius: 24px;
            font-size: 14px;
            display: none;
            z-index: 1000;
            animation: slideUp 0.3s ease;
        }

        .toast.show {
            display: block;
        }

        @keyframes slideUp {
            from {
                bottom: -50px;
                opacity: 0;
            }
            to {
                bottom: 20px;
                opacity: 1;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🚀 Gerador de Anúncios Amazon</h1>
    </div>

    <div class="container">
        <div class="info">
            ℹ️ Cole seu link de afiliado aprovado e preencha os campos
        </div>

        <div class="form-group">
            <label>🔗 Link do Produto</label>
            <input type="text" id="url" placeholder="Cole o link de afiliado">
        </div>

        <div class="form-group">
            <label>💰 Preço DE (opcional)</label>
            <input type="text" id="pf" placeholder="Ex: 1.086" inputmode="decimal">
        </div>

        <div class="form-group">
            <label>💵 PREÇO PROMOCIONAL (%)</label>
            <input type="text" id="pt" placeholder="Ex: 794,10" inputmode="decimal">
        </div>

        <div class="form-group">
            <label>🎟️ Cupom (opcional)</label>
            <input type="text" id="cp" placeholder="Ex: AMAZON10">
        </div>

        <div class="form-group">
            <label>📷 Imagem (opcional)</label>
            <input type="file" id="img" accept="image/*">
            <small>💡 Tire ou escolha uma foto</small>
        </div>

        <div class="form-group">
            <label>🖼️ Ou Link da Imagem</label>
            <input type="text" id="imgUrl" placeholder="https://...">
            <small>💡 Cole o URL da imagem</small>
        </div>

        <div class="btn-grid">
            <button class="btn btn-whatsapp" onclick="gen('wa')">💬 WhatsApp</button>
            <button class="btn btn-status" onclick="gen('st')">📊 Status</button>
            <button class="btn btn-instagram" onclick="gen('ig')">📸 Instagram</button>
            <button class="btn btn-telegram" onclick="gen('tg')">✈️ Telegram</button>
        </div>

        <div id="result" class="result">
            <img id="pimg">
            <div id="ad" class="ad-text"></div>
            <button class="btn btn-copy" onclick="copy()">📋 Copiar</button>
        </div>
    </div>

    <div id="toast" class="toast"></div>

    <script>
        let currentAd = '';

        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2000);
        }

        function gen(fmt) {
            const url = document.getElementById('url').value.trim();
            const pf = document.getElementById('pf').value.trim();
            const pt = document.getElementById('pt').value.trim();
            const cp = document.getElementById('cp').value.trim();
            const img = document.getElementById('img').files[0];
            const imgUrl = document.getElementById('imgUrl').value.trim();

            if (!url) {
                showToast('⚠️ Insira o link!');
                return;
            }

            if (!pt) {
                showToast('⚠️ Insira o preço!');
                return;
            }

            const pimg = document.getElementById('pimg');
            if (img) {
                const r = new FileReader();
                r.onload = e => {
                    pimg.src = e.target.result;
                    pimg.classList.add('show');
                };
                r.readAsDataURL(img);
            } else if (imgUrl) {
                pimg.src = imgUrl;
                pimg.classList.add('show');
                pimg.onerror = () => {
                    pimg.classList.remove('show');
                    showToast('⚠️ Erro ao carregar imagem');
                };
            } else {
                pimg.classList.remove('show');
            }

            let t = 'Produto Amazon';
            let sp = ['Confira as especificações na página'];

            if (window.location.href.includes('amazon')) {
                const te = document.querySelector('#productTitle');
                if (te) t = te.innerText.trim();
                document.querySelectorAll('#feature-bullets li span.a-list-item').forEach(e => {
                    const x = e.innerText.trim();
                    if (x && x.length > 10 && x.length < 150) sp.push(x);
                });
            }

            let ad = '';
            if (fmt === 'wa') {
                ad = t.toUpperCase() + '\n\n';
                sp.slice(0, 10).forEach(s => ad += '• ' + s + '\n');
                ad += '\n';
                if (pf && pt) ad += '🔥 De R$ ' + pf + ' | POR R$ ' + pt + ' no Pix\n';
                else ad += '🔥 POR R$ ' + pt + ' no Pix\n';
                if (cp) ad += '🟧 CUPOM: ' + cp + '\n';
                ad += '🔗 ' + url;
            } else if (fmt === 'tg') {
                ad = '🛒 ' + t.toUpperCase() + '\n\n📦 ESPECIFICAÇÕES:\n';
                sp.slice(0, 8).forEach(s => ad += '✓ ' + s + '\n');
                ad += '\n💰 PREÇO:\n';
                if (pf && pt) ad += 'De: R$ ' + pf + '\nPor: R$ ' + pt + ' no Pix 💳\n';
                else ad += 'R$ ' + pt + ' no Pix 💳\n';
                if (cp) ad += '\n🎟 Cupom: ' + cp + '\n';
                ad += '\n👉 Link: ' + url;
            } else if (fmt === 'st') {
                ad = '⚡ ' + t.toUpperCase() + '\n\n';
                if (pf && pt) ad += '💰 De R$ ' + pf + '\n🔥 POR R$ ' + pt + '\n\n';
                else ad += '🔥 R$ ' + pt + '\n\n';
                if (cp) ad += '🎟️ ' + cp + '\n\n';
                ad += '🔗 ' + url;
            } else if (fmt === 'ig') {
                ad = '✨ ' + t.toUpperCase() + '\n\n';
                if (pf && pt) ad += '💸 DE: R$ ' + pf + '\n🔥 POR: R$ ' + pt + '\n\n';
                else ad += '🔥 APENAS R$ ' + pt + '\n\n';
                if (cp) ad += '🎁 USE: ' + cp + '\n\n';
                ad += '👆 LINK NOS DESTAQUES\n' + url;
            }

            document.getElementById('ad').textContent = ad;
            document.getElementById('result').classList.add('show');
            document.getElementById('result').scrollIntoView({ behavior: 'smooth' });
            currentAd = ad;
            showToast('✅ Anúncio gerado!');
        }

        function copy() {
            navigator.clipboard.writeText(currentAd).then(() => {
                showToast('✅ Copiado!');
            });
        }
    </script>
</body>
</html>
