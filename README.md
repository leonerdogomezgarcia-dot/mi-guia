<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>IA Free Fire - Asistente</title>
  <style>
    :root {
      --robot-size: 75px;
      --chat-w: 320px;
      --chat-h: 400px;
      --red: #ff0000;
      --bg: #141419;
    }
    html,body {
      margin:0;
      padding:0;
      background:#0a0a0c;
      font-family: 'Segoe UI', Arial, sans-serif;
      color:white;
      width:100vw;
      height:100vh;
      overflow:auto; /* permite scroll si hay contenido más grande */
    }
    #robot {
      position: fixed;
      bottom: 20px;
      right: 20px;
      width: var(--robot-size);
      height: var(--robot-size);
      background: var(--red);
      border-radius: 50%;
      display:flex;
      align-items:center;
      justify-content:center;
      box-shadow: 0 0 25px var(--red);
      z-index:9999;
      cursor:grab;
      touch-action: none; /* necesario para arrastrar sin gestos del navegador */
      overflow:hidden;
      user-select:none;
    }
    #robot.grabbing { cursor:grabbing; }
    #robot img {
      width:100%;
      height:100%;
      object-fit:cover;
      pointer-events:none;
      display:block;
    }
    #chatbox {
      display:none;
      position:fixed;
      width:var(--chat-w);
      height:var(--chat-h);
      background:var(--bg);
      border:2px solid var(--red);
      border-radius:20px;
      z-index:10000;
      overflow:hidden;
      box-shadow:0 0 30px rgba(255,0,0,0.3);
    }
    #chat-header {
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:8px;
      background:var(--red);
      padding:12px 14px;
      color:white;
      font-weight:bold;
      letter-spacing:1px;
    }
    #chat-header .title { flex:1; text-align:center; }
    #closeChat {
      background:transparent;
      border:none;
      color:white;
      font-weight:bold;
      font-size:16px;
      cursor:pointer;
    }
    #chat {
      height: calc(var(--chat-h) - 80px);
      overflow-y:auto;
      padding:15px;
      display:flex;
      flex-direction:column;
      gap:10px;
      background:linear-gradient(180deg, rgba(255,0,0,0.02), transparent);
    }
    .mensaje {
      max-width:85%;
      padding:12px;
      border-radius:15px;
      font-size:14px;
      line-height:1.4;
      white-space:pre-wrap; /* respeta saltos de línea de forma segura */
      word-break:break-word;
    }
    .bot {
      background:#251212;
      border-left:4px solid var(--red);
      align-self:flex-start;
    }

    /* Pequeñas mejoras responsivas */
    @media (max-width:420px){
      :root { --robot-size:64px; --chat-w:92vw; --chat-h:56vh; }
      #chat { height: calc(var(--chat-h) - 64px); }
    }
  </style>
</head>
<body>
  <div id="robot" role="button" aria-label="Abrir chat IA Free Fire" tabindex="0">
    <img src="robot.jpg" alt="Robot IA" onerror="this.style.display='none'; this.parentElement.style.background='#aa0000'">
  </div>

  <div id="chatbox" role="dialog" aria-label="Chat IA Free Fire">
    <div id="chat-header">
      <div class="title">IA FREE FIRE TRUCOS</div>
      <button id="closeChat" aria-label="Cerrar chat">&times;</button>
    </div>
    <div id="chat" aria-live="polite"></div>
  </div>

  <script>
    const robot = document.getElementById('robot');
    const chatbox = document.getElementById('chatbox');
    const chat = document.getElementById('chat');
    const closeBtn = document.getElementById('closeChat');

    let isDragging = false;
    let moved = false;
    let pointerId = null;
    let offsetX = 0, offsetY = 0;

    // Posiciona el chat encima (o debajo si no cabe) del robot y lo ajusta a la pantalla
    function positionChatNearRobot() {
      const rect = robot.getBoundingClientRect();
      const chatW = chatbox.offsetWidth || 320;
      const chatH = chatbox.offsetHeight || 400;

      let left = rect.left + rect.width / 2 - chatW / 2;
      left = Math.max(8, Math.min(left, window.innerWidth - chatW - 8));

      let top = rect.top - chatH - 10; // encima del robot
      if (top < 8) top = rect.bottom + 10; // si no cabe encima, lo ponemos debajo

      chatbox.style.left = left + 'px';
      chatbox.style.top = top + 'px';
      chatbox.style.bottom = 'auto';
    }

    // Seguridad: agrega mensajes usando textContent (no innerHTML) y mantiene saltos de línea
    function agregarMensaje(texto) {
      const div = document.createElement('div');
      div.className = 'mensaje bot';
      // Reemplazamos <br> por saltos de línea y mostramos con pre-wrap en CSS
      div.textContent = texto.replace(/<br\s*\/?>/gi, '\n');
      chat.appendChild(div);
      chat.scrollTop = chat.scrollHeight;
      hablar(texto.replace(/<br\s*\/?>/gi, ' '));
    }

    function hablar(texto) {
      if ('speechSynthesis' in window) {
        try {
          window.speechSynthesis.cancel();
          const voz = new SpeechSynthesisUtterance(texto);
          voz.lang = 'es-ES';
          voz.pitch = 0.95;
          voz.rate = 1.0;
          window.speechSynthesis.speak(voz);
        } catch (e) {
          // speechSynthesis a veces lanza en modos restringidos
          console.warn('TTS error', e);
        }
      }
    }

    // Interacción: usa pointer events para cubrir mouse & touch
    robot.addEventListener('pointerdown', (e) => {
      e.preventDefault();
      robot.setPointerCapture(e.pointerId);
      pointerId = e.pointerId;
      isDragging = true;
      moved = false;
      const r = robot.getBoundingClientRect();
      offsetX = e.clientX - r.left;
      offsetY = e.clientY - r.top;
      robot.classList.add('grabbing');
    });

    document.addEventListener('pointermove', (e) => {
      if (!isDragging || e.pointerId !== pointerId) return;
      moved = true;
      let x = e.clientX - offsetX;
      let y = e.clientY - offsetY;

      // evita que se salga de la pantalla
      x = Math.max(0, Math.min(x, window.innerWidth - robot.offsetWidth));
      y = Math.max(0, Math.min(y, window.innerHeight - robot.offsetHeight));

      robot.style.left = x + 'px';
      robot.style.top = y + 'px';
      robot.style.right = 'auto';
      robot.style.bottom = 'auto';

      // mueve el chat relativo al robot mientras arrastra (si está visible)
      if (chatbox.style.display === 'block') {
        positionChatNearRobot();
      }
    });

    document.addEventListener('pointerup', (e) => {
      if (e.pointerId === pointerId) {
        try { robot.releasePointerCapture(e.pointerId); } catch (err) { /* ignore */ }
        isDragging = false;
        robot.classList.remove('grabbing');
        // pequeño retardo para evitar que un click sea interpretado tras soltar
        setTimeout(() => { moved = false; }, 120);
      }
    });
    document.addEventListener('pointercancel', (e) => {
      if (e.pointerId === pointerId) {
        isDragging = false;
        robot.classList.remove('grabbing');
        try { robot.releasePointerCapture(e.pointerId); } catch (err) { /* ignore */ }
      }
    });

    // Click / teclado para abrir/cerrar; ignorar si se movió
    function toggleChat() {
      if (chatbox.style.display === 'block') {
        chatbox.style.display = 'none';
        // opcional: parar TTS
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      } else {
        chatbox.style.display = 'block';
        positionChatNearRobot();
        chat.innerHTML = '';
        activarInteraccionRobot();
        // foco al chat para accesibilidad
        chatbox.focus?.();
      }
    }

    robot.addEventListener('click', (e) => {
      if (moved) return;
      toggleChat();
    });

    // Soporte teclado (Enter / Space)
    robot.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        toggleChat();
      }
    });

    closeBtn.addEventListener('click', () => {
      chatbox.style.display = 'none';
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
    });

    // --- Contenido inicial del robot ---
    function activarInteraccionRobot() {
      agregarMensaje("¡Hola, crack! Soy tu IA de Free Fire. 🤖");
      setTimeout(() => {
        agregarMensaje("Aquí tienes la sensi pro: General 98, Punto Rojo 92, Mira x2 en 95. Botón de disparo al 45% abajo.");
      }, 2500);
      setTimeout(() => {
        agregarMensaje("Consejo de mira: Haz el disparo en forma de 'J'. Baja levemente la mira y súbela con fuerza para asegurar la cabeza.");
      }, 7500);
    }

    // Ajustar chat si el usuario redimensiona ventana
    window.addEventListener('resize', () => {
      if (chatbox.style.display === 'block') positionChatNearRobot();
    });
  </script>
</body>
</html>
