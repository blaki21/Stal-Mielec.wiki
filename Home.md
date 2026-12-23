<!DOCTYPE html>
<html lang="pl">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
    <title>Mielec – moje rodzinne miasto</title>
    <style>
         :root {
            --bg: #f6f4ef;
            --surface: #ffffff;
            --text: #1d2433;
            --muted: #5b6475;
            --accent: #c8102e;
            --accent-2: #1f3a5f;
            --line: #e3dfd6;
            box-sizing: border-box;
            padding-top: env(safe-area-inset-top, 0px);
            padding-bottom: env(safe-area-inset-bottom, 0px);
        }
        
        @media (prefers-color-scheme: dark) {
             :root:not([data-theme="light"]) {
                --bg: #10141c;
                --surface: #181e29;
                --text: #eef0f4;
                --muted: #a3acbc;
                --accent: #ff5a70;
                --accent-2: #8db2e6;
                --line: #2a3242;
                color-scheme: dark;
            }
        }
        
         :root[data-theme="dark"] {
            --bg: #10141c;
            --surface: #181e29;
            --text: #eef0f4;
            --muted: #a3acbc;
            --accent: #ff5a70;
            --accent-2: #8db2e6;
            --line: #2a3242;
            color-scheme: dark;
        }
        
        * {
            box-sizing: border-box
        }
        
        html {
            scroll-padding-top: env(safe-area-inset-top, 0px)
        }
        
        body {
            margin: 0;
            background: var(--bg);
            color: var(--text);
            font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
            line-height: 1.6
        }
        
        .wrap {
            max-width: 1000px;
            margin: 0 auto;
            padding: 0 20px
        }
        
        header.nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0
        }
        
        .logo {
            font-weight: 800;
            letter-spacing: .04em;
            color: var(--accent)
        }
        /* ===== Menu: poziome na szerokim ekranie, kebab na wąskim ===== */
        
        .menu-btn {
            display: none;
            background: none;
            border: 0;
            font-family: inherit;
            cursor: pointer;
            font-size: 28px;
            line-height: 1;
            padding: 4px 12px;
            border-radius: 8px;
            color: var(--accent-2)
        }
        
        .menu-btn:hover {
            background: var(--line)
        }
        
        nav.menu a {
            color: var(--muted);
            text-decoration: none;
            margin-left: 20px;
            font-size: .95rem
        }
        
        nav.menu a:hover {
            color: var(--accent)
        }
        
        nav.menu a.on {
            color: var(--accent);
            font-weight: 600
        }
        /* Gdy napisy przestają się mieścić – zmień 760px, jeśli trzeba */
        
        @media (max-width: 760px) {
            header.nav {
                position: relative
            }
            .menu-btn {
                display: block
            }
            nav.menu {
                display: none;
                position: absolute;
                right: 0;
                top: 100%;
                margin-top: 8px;
                min-width: 200px;
                background: var(--surface);
                border: 1px solid var(--line);
                border-radius: 12px;
                padding: 8px 0;
                box-shadow: 0 8px 24px rgba(0, 0, 0, .15);
                z-index: 10
            }
            nav.menu.open {
                display: block
            }
            nav.menu a {
                display: block;
                margin: 0;
                padding: 10px 20px;
                color: var(--text)
            }
            nav.menu a:hover {
                background: var(--bg);
                color: var(--accent)
            }
            nav.menu a.on {
                color: var(--accent)
            }
        }
        
        .hero {
            padding: 64px 0 56px;
            border-bottom: 1px solid var(--line)
        }
        
        .hero small {
            color: var(--accent);
            font-weight: 700;
            letter-spacing: .12em;
            text-transform: uppercase
        }
        
        .hero h1 {
            font-size: clamp(2.6rem, 8vw, 5rem);
            line-height: 1.05;
            margin: 12px 0 16px;
            color: var(--accent-2)
        }
        
        .hero p {
            max-width: 560px;
            color: var(--muted);
            font-size: 1.1rem;
            margin: 0 0 28px
        }
        
        .btn {
            display: inline-block;
            background: var(--accent);
            color: #fff;
            padding: 12px 24px;
            border-radius: 999px;
            text-decoration: none;
            font-weight: 600
        }
        
        section {
            padding: 56px 0
        }
        
        h2 {
            font-size: 1.8rem;
            margin: 0 0 24px;
            color: var(--accent-2)
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 8px
        }
        
        .card {
            background: var(--surface);
            border: 1px solid var(--line);
            border-radius: 52px;
            padding: 24px
        }
        
        .card .ph {
            height: 120px;
            border-radius: 10px;
            margin-bottom: 16px;
            background: linear-gradient(135deg, var(--accent-2), var(--accent));
            opacity: .85
        }
        
        .card img.ph {
            display: block;
            width: 100%;
            height: 180px;
            object-fit: cover;
            opacity: 1
        }
        
        .card h3 {
            margin: 0 0 8px;
            font-size: 1.15rem
        }
        
        .card p {
            margin: 0;
            color: var(--muted);
            font-size: .95rem
        }
        
        .facts {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 20px;
            text-align: center
        }
        
        .fact b {
            display: block;
            font-size: 2rem;
            color: var(--accent)
        }
        
        .fact span {
            color: var(--muted);
            font-size: .9rem
        }
        
        .page {
            display: none
        }
        
        .page.active {
            display: block
        }
        
        .timeline {
            border-left: 3px solid var(--accent);
            padding-left: 24px;
            display: grid;
            gap: 24px
        }
        
        .tl b {
            color: var(--accent-2);
            font-size: 1.2rem
        }
        
        .tl p {
            margin: 4px 0 0;
            color: var(--muted)
        }
        
        footer {
            border-top: 1px solid var(--line);
            padding: 28px 0;
            color: var(--muted);
            font-size: .9rem;
            text-align: center
        }
    </style>
</head>

<body>
    <div class="wrap">
        <header class="nav">
            <a class="logo" href="#/" style="text-decoration:none">MKPS STAL MIELEC</a>
            <button class="menu-btn" aria-label="Menu" aria-expanded="false">⋮</button>
            <nav class="menu">
                <a href="#/" data-nav="home">Start</a>
                <a href="#/miejsca" data-nav="miejsca">Ostatnie Spotkania</a>
                <a href="#/historia" data-nav="historia">Historia</a>
                <a href="#/gracze" data-nav="gracze">Gracze</a>
                <a href="#/kontakt" data-nav="kontakt">Kontakt</a>

            </nav>
        </header>

        <div class="page" data-page="home">
            <div class="hero">
                <small>Podkarpacie · nad Wisłoką</small>
                <h1>Mielec,<br>Moje miasto, Mój klub</h1>
                <p>Nasze sportowe emocje, nad rzeką Wisłoką. Tu wszystko się zaczęło </p>
                <a class="btn" href="#/miejsca">Zobacz nasze ostatnie spotkania</a>
            </div>

            <section>
                <h2>Ostatnie Mecze</h2>
                <div class="grid">
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-1.xx.fbcdn.net/v/t1.15752-9/919393970_1105367838927926_1689516695983536041_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=100&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=d_2ZHv2v5D0Q7kNvwFWFuxL&_nc_oc=AdoKQVF_qGNu7-1x9ynL1hxdI3AqZWmApSQbEIK5bfMK6Yw66-fBHTsB1lyWcD3Xm74&_nc_zt=23&_nc_ht=scontent-waw2-1.xx&_nc_ss=7c3a8&oh=03_Q7cD7AFYYdO0QPKRuAHaG_dweb-UmTiTHOBK6SZ6Fj8b0WQnOw&oe=6B42100D"
                            alt="Turniej harytatywny" loading="lazy">
                        <h3>Stal Mielec VS Wisłoka Bębica</h3>
                        <p>3:1</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-1.xx.fbcdn.net/v/t1.15752-9/920310446_1671930361613450_822744911758972504_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=111&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=vo8EkccUT5QQ7kNvwEo9tCF&_nc_oc=AdqWv_Vh1VnjQp5XIB3c2gFOGavVLUB8x4rsROSJ2BgxqUiBnLPD99ZbcOraa5AFlEQ&_nc_zt=23&_nc_ht=scontent-waw2-1.xx&_nc_ss=7c3a8&oh=03_Q7cD7AHwdLb6vHGth8AAEY74GYPsWYPYNj5sUWtYE55whgUSEg&oe=6B421FCE"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS AKS Rzeszów</h3>
                        <p>3:2</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-1.xx.fbcdn.net/v/t1.15752-9/926321868_1830402151538266_7086360656017991183_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=101&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=O6on0eijFvYQ7kNvwG_NnQi&_nc_oc=Adrj7BYecY32rQYihfc_Q0S3rgN2MOwDCvtJe4p8OLUFVznZpVozOBJn1_AF3OgQ8Cs&_nc_zt=23&_nc_ht=scontent-waw2-1.xx&_nc_ss=7c3a8&oh=03_Q7cD7AGLkjNorfNGgMVnDd_G6PLTLSEjnSmNM7jgqwCWutxpPw&oe=6B41FFAA"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS AOZ " VOLLEY " Rzeszów</h3>
                        <p>3:0</p>
                    </div>
                </div>
            </section>

            <section>
                <h2>Nasz Klub</h2>
                <div class="facts">
                    <div class="fact"><b>Wiktoria Półbrat</b><span>Prezes</span></div>
                    <div class="fact"><b>Maciej Zubrzycki</b><span>Trener</span></div>
                    <div class="fact"><b>Maksymilian Skop</b><span>Kapitan</span></div>
                    <div class="fact"><b>Mikołaj Dymowski</b><span>Najlepiej punktujący</span></div>
                </div>
            </section>
        </div>
        <div class="page" data-page="miejsca">
            <section>
                <h2>Miejsca</h2>
                <div class="grid">
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-1.xx.fbcdn.net/v/t1.15752-9/919393970_1105367838927926_1689516695983536041_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=100&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=d_2ZHv2v5D0Q7kNvwFWFuxL&_nc_oc=AdoKQVF_qGNu7-1x9ynL1hxdI3AqZWmApSQbEIK5bfMK6Yw66-fBHTsB1lyWcD3Xm74&_nc_zt=23&_nc_ht=scontent-waw2-1.xx&_nc_ss=7c3a8&oh=03_Q7cD7AFYYdO0QPKRuAHaG_dweb-UmTiTHOBK6SZ6Fj8b0WQnOw&oe=6B42100D"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS Wisłoka Bębica</h3>
                        <p>3:1</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-1.xx.fbcdn.net/v/t1.15752-9/920310446_1671930361613450_822744911758972504_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=111&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=vo8EkccUT5QQ7kNvwEo9tCF&_nc_oc=AdqWv_Vh1VnjQp5XIB3c2gFOGavVLUB8x4rsROSJ2BgxqUiBnLPD99ZbcOraa5AFlEQ&_nc_zt=23&_nc_ht=scontent-waw2-1.xx&_nc_ss=7c3a8&oh=03_Q7cD7AHwdLb6vHGth8AAEY74GYPsWYPYNj5sUWtYE55whgUSEg&oe=6B421FCE"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS AKS Rzeszów</h3>
                        <p>3:2</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-1.xx.fbcdn.net/v/t1.15752-9/926321868_1830402151538266_7086360656017991183_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=101&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=O6on0eijFvYQ7kNvwG_NnQi&_nc_oc=Adrj7BYecY32rQYihfc_Q0S3rgN2MOwDCvtJe4p8OLUFVznZpVozOBJn1_AF3OgQ8Cs&_nc_zt=23&_nc_ht=scontent-waw2-1.xx&_nc_ss=7c3a8&oh=03_Q7cD7AGLkjNorfNGgMVnDd_G6PLTLSEjnSmNM7jgqwCWutxpPw&oe=6B41FFAA"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS AOZ " VOLLEY " Rzeszów</h3>
                        <p>3:0</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-2.xx.fbcdn.net/v/t1.15752-9/920012392_1757419022023604_5768412711339391710_n.jpg?stp=dst-jpg_tt6&cstp=mx1536x2048&ctp=s1536x2048&_nc_cat=101&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_ohc=aDhhFQGs09UQ7kNvwHFBq_P&_nc_oc=Adph1N2RB6T7kNrDikOfoAYy-Dg3B2BzAu4LuWzA2BfXN2nv5tw-L2LEmkdXq1t0KKw&_nc_zt=23&_nc_ht=scontent-waw2-2.xx&_nc_ss=7c3a8&oh=03_Q7cD7AFGjzWZ2FOyEtiuQCQ4atPDCcsJvKqZohMfXIWxDt6aaA&oe=6B420545"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS TSV Sanok</h3>
                        <p>2:3</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://lh3.googleusercontent.com/rd-d/ALs6j_EuqnJb1F47nqOlr2g_0LPPTJjj72hCpmjf4mXHL0HHaCLl3gA4UfJp7Q0d2khEtRbffEvwX_WEB2Qh9esYiEXcyZB8QlMi9Lj5R2NcYuqX4uDamQEyadZ0FIC3Arb0CLtT0zKyU_qWn0eH3Br5ASf57tsLv2KUpxuwiRebMdQspKDxK8nfReG77cioTOm7KxBhuc40X0Gvi9XUjkUWwtn-VAly6TFvSt1VFiX8DuU1eDXu7JW-4uh3hFL_Zl2JjMKIgbrPo0uBTy9LlMrxgMv4eVJyHKLw3kzhv-f3uJDD_Nh-yTPOES6oHDWbG5VTwL8LfwYuXqVA1JIiggq3LZa8w8INEk9XMFc7O73MpPSbTO55D2CxzI9bA5pNSy_UwBP3AOQRAYwQQldx1bKcGZ3jhhBJoPEVbmtIPXzA1Y0QdToCfToPHne612jgNhK61RznDSAzXi0A7yPUIhVeSF1aHWyK1x1hk62ZoeUaL5O5va7yi1zduEbJ6XxRPH62JRNEIJPPa8U3iwNRCQaNVPBdDahHKcKm0uj2y3qdl9Nz-NRCgk5XB0WmMwQo5jzj4HvFd0MJVy3i6LTAg6J4OWePNl8bh1aZ_FdrSWzMxweynX-pmRwdX5EdovNpDhco4HmZgmFrLeBtQSw3NxqM5bzKWKQkjokUlxRt0-TFH8-QmL7jh6MWWDVEf_db8zp23-R22mLDP13AW4nxU_KcmwFLwl_IuC4DOVH_Od3gnuUGJBhwETiUtKbtVjHSzbRf_qeJKrerL1hTDsfoVu2jn69XFusvV338MkNHnaFe_ZMz1tLd9PJlXOAk-DyUtAfh4rPXYLMIO2hN9HEnjtend7LPdGerfEAtDMD6FSbVvUnXkpH_o3S66zJIASEPSuV6lXe3Ky2XDWl0hgU58yblARlEjrgrrvPaMW4HLVibu0_P1OeqndXFuZKpEBTs8rdjUM6Jg0dEpIJo5mR8IV0sytBCxBLBtRTNbglAgo0FD8IgEWZQmTv5C1GbIA1j0ftpn3TdCUZD7sHU3P3GQJTRqdj06iJn03aXsuhITczfgRduMcZq6nBjueEKa7boyLDzYDPyALC6vQ_tBUuo0EvpD7bom6pliyCJyb0TsIwWOJ6OLtzTz3b5BPZ2qXVs9TVRj2-FxGBxKqOIF0-XLDVgIvdr8fO_3p4qzNH5B1k4fVJxsRNZWQivDD7SuwI-njS4InJZ6EtcLqQjwkN39o1aXYezsdg4_UiDpDRYLRs1RNA2c4xML57cWQ074UjSGb29fw0OVGeg8hy3jl3nHHU=w1920-h1039?auditContext=prefetch"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS UKS Dębowiec</h3>
                        <p>3:0</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://lh3.googleusercontent.com/rd-d/ALs6j_HG72PRTKdlIGuphlMpMKprHMWWdKE8uIlQGuKpfMY3V3aONB3AbAMOfArECbkSH-h-Puvo653ON32QQ7haBFsA4HBrk8nGzTzoCn2oalrJVo_ahcsvKM4TkxR2jC7lHQTo1d6WHuonI3n4NnIhPf2yoUvnGOZtbf3z7osI7baSCHJhgnaRS-3HN7wLD8P_VDmKIDZWR6mx7z8DhmIg3EtxYvorNO-WzbVSfzSaRPrQhAhXzdbrexY9HaS1tr0e-kJE8wo0fDqXDn9ghyaZ6s3uDlifTAe89jKsw4WjBymNtoa4_4vMIRCjRkQ-4fLWO-3nNL-dbkoTPjY9tj9chdfZRNDI5YsRz9HGefaieKt8iyGGSmMJki1xjpQzzHnn5CvZin3Jl4WEVy_egp2uw5xUEVbnPNb3jzp7PlEfozCuLoE1o0mDi5snTVUTrJJ2g_9dYmYKNKcbMi8z0zat9AEQGIFGPPKgnvvq80EKY92H5zSmBKad3jLLl_XJw9dXi00ftENhQpKRAxV9vJtMVL-c__-LHHZPNDaMPxAkd6ArOFFUO8c9ip8qVks4Yn3yx_scgYB0kT-OdOdXDML0lBAEytDv2S8F915o1mn0g7N9NE5aQLRydD-sJB5dX0jhzbuWCduZBgQMwC9AS-WvXOyvyFUHS7IczrI0VfTV-gJrIz8pgSfdeEMSW4y84YJSX29TRkUkn_bdzoeSxDjNN2n_QlflYAcwNrvE-N_46FmeDouhS0NXJlJyWLIG6WWQvIooLDuXolCxxJQg_nQRWi0XjI-sDoHxLRo0uvQwhyLWYJ_0rpEr8nLbeOe3CmaupHxkawTk0sWhBo057-H2M_TGwGhiTgzIgtzgC6cfB4hjUEBw6ulN8g0EdnqsF7oO21p4MzdvAK0NoUK4X0dR5XnmVeSe9-5Jy8YwOZy1n-FpzVWi7Wn5j3Thv266ts3Pz6-qS1Vn0z3pUSmFd9qF-XH9nrbyMZEAaawFJ3wPXl1rt0dHDyxI2hwdyBbUG6cJPvvp7tfuAauueglPSY5eCCt72Xlti7aTyQTwnasIAUeUUAMayynZxTSty3edLy-iCg-iZ7p3D-j5JvjM5kcDA2ScT0gjPV5HQhAnSgPk9ZrUoDGsLKPYhcvAWCRJJHB4ZV8gIz785ljpWW8qiIe9rQ5zubwX18sj55CArbX71-3yfAA7lc1-l_iv4-U_y-ZDhraR4pDaagqBQp6IG-zWEBidojEvl2swmrJZ-8kTLWIAtVJvafs8bA=w1920-h1039?auditContext=forDisplay"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS AKS Rzeszów</h3>
                        <p>3:1</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://lh3.googleusercontent.com/rd-d/ALs6j_GXTPnIWiOOMlXk2nik6WDAHtvqQcGZ5kYaBCsAWK1BWkEzpkDdIgohqE1MVUZhzGkyj8xdU7asBS0wcxHxejjaX9-mRm4aTagFdS0ZdISldRRyFW1e99annPDjiBY9c2T78qoqMdW2i8ZHbbtqXEbpcDAVlSTQhdrYVXsMRMnCJOcy9WNEJORpiQiNA-ytN-L7_CZrpt_JLPERSjIzcBCf_ls0y7oQmJ9bVEmIrJlW7reC9QRxNTIIi8yJQ11yknvm59MPmlHxh8P_CvDLKF0m1rJwd95R4y5I31d_GPWrEVLvY2to7LfJD21nMFwAXOiwlZKqiXHCusOAOxurSV2p_C43h_Cv-5rUSnRyQFKRae4zw-C3g05XRyEVP5xHcYT4yuPKISE-BVh4hT2brrshKWY_8tVCqONUJ41s3aRGA-ac7EoV9J5sjvhkUVwiMnOZofdmqqC4wjr_gy1BtxmE9XPt-p1VK-n6JVPPsvF21T4_W4gsRGo0lVeMXySr_8NzSlV4bqF7dU9su7VgtEneCHQGJ-PiFdFCJBhYXsuA4JtPfUvvJ1UB0TM5XPaetGQC-0lwHNscMaK-coF--4rmt8Cwjbjiu-2MUW_OopIGWfVRRAvrhlsVPrvfUl3TdMkFdoE7zrgaCRGlORQopaQH7V5WC7z6utolME76KArwi2oU46gjZa0RLdn3bVkhZDMDFJK2cVeOZPF7O3yd3Cqkz0jqRtrGJG2PK5kasEidqTM8ueRQdHfCdiyL-Sy6aa60BGH0469JzBMSSlbsS2EU5pxFZ09HjgUm_RQfm_YewDY2Bxh7XiP5vIZBTebImnVAmweW_zaYmlm-DJakkEafK5EvpM1SVkiKLz2rdi71Vf-x6pn5SMf2oh_DWMtdJNXe5WrzIcnPenXr4645KpOJnuPb3nmcQTJJlI7Su_svENYN7cJ_mh-oaxp1ddpWRk0RBJJlx-pItVd1gFs-ffXrHOOe5zPqsFWspeiiB97VC3v9IAmFn66cgm9TosnKN69q0UJOIaqR7ggsGFZ-hgMpAnYPDnxJoFdFzuvk_A5UHxkJnt4J-7edOKw3qGQNDo2IX9tVpf-ul7_yCkbG_OU4W5WF3wo4f1a8g1eZYVfam9xgMQ8QVaPvcbr91AMOgCPCXXV5gYfXApIp4PcbpsylPpRf4rufwnBozpm97Ua7rwts2xx4tLOd3ZUPDwkSzjkKZqvPN2969Zo11q7GlL8PpCEyTm2IM4sPi4wmDis2CpkDDzcHI-4=w1920-h1039?auditContext=prefetch"
                            alt="" loading="lazy">
                        <h3>Stal Mielec VS ŁKT Trześń</h3>
                        <p>3:0</p>
                    </div>
                    <div class="card">
                        <img class="ph" src="https://scontent-waw2-2.xx.fbcdn.net/v/t39.99422-6/859829610_3297920333734717_5517151906554806448_n.png?stp=dst-jpg_tt6&cstp=mx1080x1350&ctp=s640x640&_nc_cat=102&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=127cfc&_nc_ohc=2Jl-y4BsZZ4Q7kNvwEgy49w&_nc_oc=AdpkWxo9ZaFCTV81odn4WLyIm4s3WtwQ0s8pBX-uG3BlTGyznYwfQkJu2LTCQpYssEk&_nc_zt=14&_nc_ht=scontent-waw2-2.xx&_nc_gid=eQ-9RsMpWjh6m8UWTcBBXw&_nc_ss=7c3a8&oh=00_AQWroWANZHWn8VV2eCYiIZaQ-SVG_0HojqES3fe-Daujfg&oe=6B206037"
                            alt="" loading="lazy">
                        <h3>Stal Mielec na ustach dziennikarzy</h3>
                        <p></p>
                    </div>
                </div>
            </section>
        </div>

        <div class="page" data-page="gracze">
            <section>
                <h2>Nasz zespół</h2>
                <div class="card">
                    <p><b>Rozgrywający: </b> <br> (C) Maksymilian Skop <br> Nazar Krupa <br> Filip Wawryka
                    </p>
                    <p><br><b>Przyjmujący: </b> <br> Mikołaj Dymowski <br> Olaf Owerczuk <br> Szymon Kowalik <br> Hubert Gieracki <br> Błażej Gracz
                    </p>
                    <p><br><b>Atakujący: </b> <br> Jakub Nowak-Marcoń <br> Franciszek Pawełek
                    </p>
                    <p><br><b>Środkowi: </b> <br> Karol Piskor <br> Kacper Bujak <br> Ignacy Stochmal
                    </p>
                    <p><br><b>Libero: </b> <br> Jakub Rybak <br> Łukasz Krawczyk

                    </p>

                </div>
            </section>
        </div>
        <div class="page" data-page="historia">
            <section>
                <h2>Historia Mielca</h2>
                <div class="timeline">
                    <div class="tl"><b>1960</b>
                        <p>Powstanie Klubu i rozpoczęcie gry w II Lidze </p>
                    </div>
                    <div class="tl"><b>1972</b>
                        <p>Powstanie sekcji Juniorskiej</p>
                    </div>
                    <div class="tl"><b>1975/1976</b>
                        <p>1.Miejsce w Pucharu Polski </p>
                    </div>
                    <div class="tl"><b>1970/1971</b>
                        <p>2.Miejsce w Pucharu Polski </p>
                    </div>
                    <div class="tl"><b>2003</b>
                        <p>Zamknięcie klubu</p>
                    </div>
                    <div class="tl"><b>2025</b>
                        <p>Odrodzenie Klubu</p>
                    </div>
                    <div class="tl"><b>2026</b>
                        <p>Powrót do rozgrywek ligowych <br> w podkarpackiej l idze Juniorów</p>
                    </div>
                    <div class="tl"><b>Październik 2026</b>
                        <p>Odejście Kapitana (Fabiana Rajzera) <br> ponieważ rozpoczął studia na AGH</p>
                    </div>
                </div>
            </section>
        </div>

        <div class="page" data-page="kontakt">
            <section>
                <h2>Kontakt</h2>
                <div class="card">
                    <p>Masz pytania, chcesz do nas dołączyć? Napisz do nas: <b>stal.mielec@gmail.com</b></p>
                </div>
            </section>
        </div>

        <footer>© 2026 · Strona o Mielcu · projekt w trakcie tworzenia</footer>

    </div>

    <script>
        (function() {
            var pages = document.querySelectorAll('.page'),
                links = document.querySelectorAll('[data-nav]'),
                btn = document.querySelector('.menu-btn'),
                menu = document.querySelector('nav.menu');

            function closeMenu() {
                menu.classList.remove('open');
                btn.setAttribute('aria-expanded', 'false');
            }

            function route() {
                var k = (location.hash.replace('#/', '') || 'home');
                if (!document.querySelector('[data-page="' + k + '"]')) k = 'home';
                pages.forEach(function(p) {
                    p.classList.toggle('active', p.dataset.page === k)
                });
                links.forEach(function(a) {
                    a.classList.toggle('on', a.dataset.nav === k)
                });
                closeMenu(); // zwija menu po wybraniu podstrony
                window.scrollTo(0, 0);
            }
            window.addEventListener('hashchange', route);

            // otwiera / zamyka menu przyciskiem ⋮
            btn.addEventListener('click', function() {
                var open = menu.classList.toggle('open');
                btn.setAttribute('aria-expanded', open);
            });

            // zwija menu 
            document.addEventListener('click', function(e) {
                if (!menu.contains(e.target) && !btn.contains(e.target)) closeMenu();
            });

            route();
        })();
    </script>
</body>

</html>