<!DOCTYPE html>
<html lang="sk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Všetko najlepšie, mami!</title>
    <style>
        /* Jazzová paleta: Tmavomodrá, Zlatá, Krémová */
        :root {
            --jazz-dark: #1a1e29;     /* Hlboká noc */
            --jazz-gold: #d4af37;     /* Zlatá */
            --jazz-accent: #f4e4bc;    /* Krémový pergamen */
            --jazz-glow: rgba(212, 175, 55, 0.3);
        }

        body {
            background-color: var(--jazz-dark);
            /* Vytvoríme efekt jemných svetielok (bokeh) na pozadí */
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(212, 175, 55, 0.05) 0%, transparent 20%),
                radial-gradient(circle at 80% 70%, rgba(212, 175, 55, 0.05) 0%, transparent 20%);
            color: var(--jazz-accent);
            font-family: 'Georgia', serif; /* Elegantnejší font */
            display: flex;
            justify-content: center;
            margin: 0;
            padding: 40px 20px;
        }

        .card {
            max-width: 600px;
            width: 100%;
            background: rgba(255, 255, 255, 0.05);
            padding: 40px;
            border-radius: 2px;
            border: 1px solid var(--jazz-gold); /* Zlatý rámik */
            box-shadow: 0 0 30px rgba(0,0,0,0.5), inset 0 0 15px var(--jazz-glow);
            text-align: center;
            position: relative;
        }

        /* Ozdobné rohy pre jazzový štýl */
        .card::before {
            content: "✦";
            position: absolute;
            top: 10px;
            left: 10px;
            color: var(--jazz-gold);
        }

        h1 { 
            font-style: italic;
            font-weight: normal;
            color: var(--jazz-gold);
            font-size: 2.5rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            margin-bottom: 10px;
        }

        p {
            font-size: 1.2rem;
            line-height: 1.8;
            letter-spacing: 0.5px;
        }

        .playlist {
            margin-top: 40px;
            text-align: left;
        }

        .song-item {
            background: rgba(212, 175, 55, 0.1);
            margin-bottom: 20px;
            padding: 15px;
            border-bottom: 1px solid var(--jazz-gold);
            transition: 0.3s;
        }

        .song-item:hover {
            background: rgba(212, 175, 55, 0.15);
        }

        .song-item label {
            display: block;
            color: var(--jazz-gold);
            text-transform: uppercase;
            font-size: 0.8rem;
            letter-spacing: 2px;
            margin-bottom: 10px;
        }

        audio { 
            width: 100%; 
            filter: sepia(20%) contrast(90%) opacity(0.8); /* Aby prehrávač vizuálne sedel */
        }

        .footer {
            margin-top: 30px;
            font-size: 0.8rem;
            color: var(--jazz-gold);
            opacity: 0.6;
        }
    </style>
</head>
<body>

<div class="card">
    <h1>Všetko najlepšie, mami</h1>
    <p>Nech tento večer znie tvojimi obľúbenými tónmi. <br> S láskou k tvojim narodeninám.</p>

    <div class="playlist" id="playlist">
        </div>

    <div class="footer">S láskou vytvorené v roku 2026</div>
</div>

<script>
    const playlistContainer = document.getElementById('playlist');
    const pocetSkladieb = 6;
    const nazvySkladieb = [
        "Ranná káva a pohoda",
        "Jazzová klasika",
        "Pre krásne popoludnie",
        "Kúsok nostalgie",
        "Tvoja najobľúbenejšia",
        "Narodeninový tanec"
    ];

    for (let i = 1; i <= pocetSkladieb; i++) {
        const songDiv = document.createElement('div');
        songDiv.className = 'song-item';
        
        songDiv.innerHTML = `
            <label>${nazvySkladieb[i-1]}</label>
            <audio controls>
                <source src="hudba${i}.mp3" type="audio/mpeg">
            </audio>
        `;
        playlistContainer.appendChild(songDiv);
    }
</script>

</body>
</html>
