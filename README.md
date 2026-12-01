<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Objectif Brevet — Espace d'Elliot</title>

    <!-- Polices Google Fonts : Fredoka (titres dynamiques) & Plus Jakarta Sans (corps de texte) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        /* =====================================================================
           DESIGN TOKENS & PALETTE CHALEUREUSE / SOLAIRE
           ===================================================================== */
        :root {
            --bg-cream: #FFFBF5;
            --bg-surface: #FFFFFF;
            --bg-warm-tint: #FFF3E6;
            --border-warm: #F4DEC6;

            --coral: #FF6B6B;
            --coral-dark: #E04F4F;
            --apricot: #FF9E44;
            --apricot-dark: #DF7B22;
            --amber: #FFB703;
            --terracotta: #E85D04;
            --terracotta-dark: #B84600;

            --text-primary: #2B1E16;
            --text-secondary: #6E5849;
            --text-muted: #9A8272;

            --success-bg: #ECFDF5;
            --success-border: #10B981;
            --success-text: #065F46;

            --error-bg: #FFF1F2;
            --error-border: #FF6B6B;
            --error-text: #9F1239;

            --radius-sm: 12px;
            --radius-md: 18px;
            --radius-lg: 26px;
            --radius-xl: 32px;

            --shadow-soft: 0 10px 28px -12px rgba(232, 93, 4, 0.14);
            --shadow-card: 0 16px 36px -14px rgba(43, 30, 22, 0.12);
            --shadow-hero: 0 22px 48px -16px rgba(232, 93, 4, 0.28);
        }

        /* Reset et base typographique */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            background-color: var(--bg-cream);
            color: var(--text-primary);
            font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.55;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        h1, h2, h3, .font-display {
            font-family: 'Fredoka', 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
            letter-spacing: -0.01em;
        }

        button {
            font-family: inherit;
            cursor: pointer;
            border: none;
            background: none;
            color: inherit;
        }

        button:focus-visible {
            outline: 3px solid var(--terracotta);
            outline-offset: 2px;
        }

        /* =====================================================================
           ANIMATIONS (AVEC RESPECT STRICT DE PREFERS-REDUCED-MOTION)
           ===================================================================== */
        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(16px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes modalPop {
            from {
                opacity: 0;
                transform: scale(0.94) translateY(12px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        @keyframes floatShapeA {
            0%, 100% {
                transform: translateY(0px) rotate(0deg);
            }
            50% {
                transform: translateY(-14px) rotate(7deg);
            }
        }

        @keyframes floatShapeB {
            0%, 100% {
                transform: translateY(0px) rotate(0deg);
            }
            50% {
                transform: translateY(12px) rotate(-8deg);
            }
        }

        @keyframes gentleShake {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-7px); }
            40% { transform: translateX(7px); }
            60% { transform: translateX(-5px); }
            80% { transform: translateX(5px); }
        }

        .anim-enter {
            animation: fadeSlideUp 0.42s cubic-bezier(0.22, 1, 0.36, 1) both;
        }

        .anim-stagger {
            opacity: 0;
            animation: fadeSlideUp 0.44s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        .anim-modal {
            animation: modalPop 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        .anim-shake {
            animation: gentleShake 0.42s ease-in-out;
        }

        .float-a {
            animation: floatShapeA 6s ease-in-out infinite;
        }

        .float-b {
            animation: floatShapeB 7.2s ease-in-out infinite;
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: 0.01ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: 0.01ms !important;
            }
            .anim-stagger {
                opacity: 1 !important;
            }
        }

        /* =====================================================================
           MISE EN PAGE & COMPOSANTS
           ===================================================================== */
        #confetti-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 200;
        }

        .app-shell {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Barre supérieure */
        .topbar {
            position: sticky;
            top: 0;
            z-index: 40;
            background: rgba(255, 251, 245, 0.9);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border-warm);
        }

        .topbar-inner {
            max-width: 1040px;
            margin: 0 auto;
            padding: 12px 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .brand-btn {
            display: flex;
            align-items: center;
            gap: 12px;
            text-align: left;
            padding: 4px 6px;
            border-radius: var(--radius-sm);
            transition: transform 0.2s ease;
        }

        .brand-btn:hover {
            transform: translateY(-1px);
        }

        .brand-mark {
            width: 42px;
            height: 42px;
            border-radius: 14px;
            background: linear-gradient(135deg, var(--coral), var(--apricot), var(--amber));
            display: flex;
            align-items: center;
            justify-content: center;
            color: #FFFFFF;
            box-shadow: 0 8px 18px -6px rgba(232, 93, 4, 0.45);
            flex-shrink: 0;
        }

        .brand-title {
            font-family: 'Fredoka', sans-serif;
            font-weight: 700;
            font-size: 1.12rem;
            line-height: 1.1;
            color: var(--text-primary);
            display: block;
        }

        .brand-sub {
            font-size: 0.76rem;
            font-weight: 700;
            color: var(--terracotta);
            display: block;
            margin-top: 2px;
        }

        .topbar-right {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .breadcrumb-pill {
            display: none;
            font-size: 0.78rem;
            font-weight: 700;
            color: var(--text-secondary);
            background: var(--bg-warm-tint);
            border: 1px solid var(--border-warm);
            padding: 7px 14px;
            border-radius: 999px;
            max-width: 340px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        @media (min-width: 720px) {
            .breadcrumb-pill {
                display: inline-block;
            }
        }

        .btn-home-top {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            padding: 9px 15px;
            border-radius: var(--radius-sm);
            font-size: 0.86rem;
            font-weight: 700;
            background: var(--bg-warm-tint);
            color: var(--terracotta-dark);
            border: 1px solid var(--border-warm);
            transition: all 0.2s ease;
        }

        .btn-home-top:hover {
            background: var(--terracotta);
            color: #FFFFFF;
            border-color: var(--terracotta);
        }

        .main-content {
            flex: 1;
            width: 100%;
            max-width: 1040px;
            margin: 0 auto;
            padding: 28px 20px 48px;
        }

        .footer {
            background: var(--bg-surface);
            border-top: 1px solid var(--border-warm);
            padding: 18px 20px;
            text-align: center;
            font-size: 0.85rem;
            color: var(--text-secondary);
        }

        .footer strong {
            color: var(--terracotta-dark);
        }

        /* =====================================================================
           ÉCRAN 1 : ACCUEIL
           ===================================================================== */
        .hero-card {
            position: relative;
            overflow: hidden;
            border-radius: var(--radius-xl);
            background: linear-gradient(130deg, var(--coral) 0%, var(--apricot) 54%, var(--amber) 100%);
            color: #FFFFFF;
            padding: 36px 28px;
            box-shadow: var(--shadow-hero);
            margin-bottom: 32px;
        }

        @media (min-width: 768px) {
            .hero-card {
                padding: 46px 44px;
            }
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 680px;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(255, 255, 255, 0.22);
            backdrop-filter: blur(6px);
            padding: 6px 14px;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            margin-bottom: 16px;
        }

        .hero-title {
            font-size: clamp(2rem, 4.5vw, 3rem);
            font-weight: 700;
            line-height: 1.12;
            margin: 0 0 14px;
            text-shadow: 0 2px 12px rgba(43, 30, 22, 0.14);
        }

        .hero-desc {
            font-size: clamp(1rem, 2vw, 1.14rem);
            line-height: 1.6;
            margin: 0;
            color: rgba(255, 255, 255, 0.96);
            font-weight: 500;
        }

        /* Formes géométriques flottantes subtiles sur l'accueil */
        .hero-shapes {
            position: absolute;
            inset: 0;
            pointer-events: none;
            z-index: 1;
        }

        .shape-1 {
            position: absolute;
            top: 16px;
            right: 8%;
            width: 84px;
            height: 84px;
            opacity: 0.2;
        }

        .shape-2 {
            position: absolute;
            bottom: 18px;
            right: 22%;
            width: 64px;
            height: 64px;
            opacity: 0.22;
        }

        .shape-3 {
            position: absolute;
            top: 44%;
            right: 4%;
            width: 54px;
            height: 54px;
            opacity: 0.18;
        }

        .section-heading {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--text-primary);
            margin: 0 0 16px;
        }

        .subject-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 22px;
        }

        @media (min-width: 768px) {
            .subject-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 26px;
            }
        }

        .subject-card {
            background: var(--bg-surface);
            border: 2px solid var(--border-warm);
            border-radius: var(--radius-lg);
            padding: 28px;
            text-align: left;
            box-shadow: var(--shadow-soft);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.25s ease, box-shadow 0.25s ease;
        }

        .subject-card:hover {
            transform: translateY(-6px);
            border-color: var(--apricot);
            box-shadow: var(--shadow-card);
        }

        .subject-card.grammaire:hover {
            border-color: var(--coral);
        }

        .subject-icon {
            width: 58px;
            height: 58px;
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #FFFFFF;
            margin-bottom: 20px;
            box-shadow: 0 10px 20px -8px rgba(232, 93, 4, 0.45);
        }

        .subject-icon.maths {
            background: linear-gradient(135deg, var(--apricot), var(--terracotta));
        }

        .subject-icon.grammaire {
            background: linear-gradient(135deg, var(--coral), var(--terracotta));
        }

        .subject-top-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 10px;
        }

        .subject-title {
            font-size: 1.65rem;
            font-weight: 700;
            margin: 0;
            color: var(--text-primary);
        }

        .chip-count {
            font-size: 0.76rem;
            font-weight: 800;
            padding: 5px 12px;
            border-radius: 999px;
            background: var(--bg-warm-tint);
            color: var(--terracotta-dark);
            border: 1px solid var(--border-warm);
        }

        .subject-desc {
            font-size: 0.94rem;
            color: var(--text-secondary);
            margin: 0 0 22px;
        }

        .subject-cta {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 0.92rem;
            font-weight: 800;
            color: var(--terracotta-dark);
            transition: gap 0.2s ease;
        }

        .subject-card:hover .subject-cta {
            gap: 12px;
        }

        /* =====================================================================
           ÉCRAN 2 : SÉLECTION DES CHAPITRES
           ===================================================================== */
        .back-link {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: 0.88rem;
            font-weight: 700;
            color: var(--text-secondary);
            padding: 6px 2px;
            margin-bottom: 10px;
            transition: color 0.2s ease;
        }

        .back-link:hover {
            color: var(--terracotta-dark);
        }

        .page-title {
            font-size: clamp(1.6rem, 3.2vw, 2.25rem);
            font-weight: 700;
            margin: 0 0 6px;
            color: var(--text-primary);
        }

        .page-subtitle {
            font-size: 0.95rem;
            color: var(--text-secondary);
            margin: 0 0 26px;
        }

        .chapters-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 18px;
        }

        @media (min-width: 640px) {
            .chapters-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (min-width: 940px) {
            .chapters-grid {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        .chapter-card {
            background: var(--bg-surface);
            border: 2px solid var(--border-warm);
            border-radius: var(--radius-md);
            padding: 22px;
            text-align: left;
            box-shadow: var(--shadow-soft);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.24s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.22s ease, box-shadow 0.22s ease;
        }

        .chapter-card:hover {
            transform: translateY(-5px);
            border-color: var(--apricot);
            box-shadow: var(--shadow-card);
        }

        .chapter-card.featured-pythagore {
            border-color: var(--coral);
            background: linear-gradient(180deg, #FFFFFF 0%, #FFF7F2 100%);
        }

        .chapter-meta {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            margin-bottom: 14px;
            flex-wrap: wrap;
        }

        .chapter-num {
            width: 34px;
            height: 34px;
            border-radius: 10px;
            background: linear-gradient(135deg, var(--coral), var(--apricot));
            color: #FFFFFF;
            font-weight: 800;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .chapter-badges {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-wrap: wrap;
        }

        .badge-tag {
            font-size: 0.72rem;
            font-weight: 800;
            padding: 4px 10px;
            border-radius: 999px;
            background: var(--bg-warm-tint);
            color: var(--text-secondary);
        }

        .badge-geo {
            background: #FFF0D6;
            color: var(--terracotta-dark);
            border: 1px solid rgba(255, 183, 3, 0.55);
        }

        .badge-star {
            background: var(--coral);
            color: #FFFFFF;
        }

        .chapter-title {
            font-size: 1.15rem;
            font-weight: 700;
            margin: 0 0 8px;
            color: var(--text-primary);
            line-height: 1.3;
        }

        .chapter-desc {
            font-size: 0.88rem;
            color: var(--text-secondary);
            margin: 0 0 18px;
        }

        .chapter-footer {
            padding-top: 12px;
            border-top: 1px solid var(--border-warm);
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-size: 0.82rem;
            font-weight: 800;
            color: var(--terracotta-dark);
        }

        /* =====================================================================
           ÉCRAN 3 : FICHE DE LEÇON & MODALE
           ===================================================================== */
        .panel-card {
            background: var(--bg-surface);
            border: 2px solid var(--border-warm);
            border-radius: var(--radius-xl);
            padding: 26px 22px;
            box-shadow: var(--shadow-card);
        }

        @media (min-width: 640px) {
            .panel-card {
                padding: 36px;
            }
        }

        .lesson-top-bar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            flex-wrap: wrap;
            margin-bottom: 16px;
        }

        .step-badge {
            font-size: 0.76rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            padding: 6px 13px;
            border-radius: 999px;
            background: #FFF0D6;
            color: var(--terracotta-dark);
        }

        .lesson-header {
            display: flex;
            align-items: flex-start;
            justify-content: space-between;
            gap: 16px;
            flex-wrap: wrap;
            padding-bottom: 20px;
            margin-bottom: 24px;
            border-bottom: 1px solid var(--border-warm);
        }

        .lesson-kicker {
            font-size: 0.78rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--terracotta);
            display: block;
            margin-bottom: 4px;
        }

        .btn-ghost-warm {
            padding: 10px 15px;
            border-radius: var(--radius-sm);
            font-size: 0.84rem;
            font-weight: 700;
            background: var(--bg-warm-tint);
            color: var(--text-primary);
            border: 1px solid var(--border-warm);
            transition: background-color 0.2s ease;
        }

        .btn-ghost-warm:hover {
            background: #FFE7CC;
        }

        .lesson-blocks {
            display: flex;
            flex-direction: column;
            gap: 18px;
        }

        .lesson-box {
            border-radius: var(--radius-md);
            padding: 20px;
        }

        .box-essential {
            background: linear-gradient(135deg, #FFF7EC 0%, #FFECD6 100%);
            border: 1.5px solid rgba(255, 158, 68, 0.55);
        }

        .box-diagram {
            background: var(--bg-cream);
            border: 1.5px solid var(--border-warm);
        }

        .box-example {
            background: #FFFDF9;
            border: 1.5px solid rgba(255, 183, 3, 0.55);
        }

        .box-tip {
            background: var(--error-bg);
            border: 1.5px solid rgba(255, 107, 107, 0.45);
            display: flex;
            align-items: flex-start;
            gap: 14px;
        }

        .box-label {
            font-size: 0.78rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            margin: 0 0 8px;
            display: flex;
            align-items: center;
            gap: 7px;
        }

        .box-essential .box-label { color: var(--terracotta-dark); }
        .box-diagram .box-label { color: var(--apricot-dark); }
        .box-example .box-label { color: #B46900; }
        .box-tip .box-label { color: var(--error-text); margin-bottom: 4px; }

        .tip-icon-circle {
            width: 28px;
            height: 28px;
            border-radius: 9px;
            background: var(--coral);
            color: #FFFFFF;
            font-weight: 800;
            font-size: 0.95rem;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            margin-top: 2px;
        }

        .lesson-text {
            margin: 0;
            font-size: 0.96rem;
            color: var(--text-primary);
            white-space: pre-line;
        }

        .lesson-list {
            margin: 0;
            padding-left: 20px;
            color: var(--text-primary);
            font-size: 0.95rem;
        }

        .lesson-list li + li {
            margin-top: 6px;
        }

        .lesson-cta-bar {
            margin-top: 28px;
            padding-top: 22px;
            border-top: 1px solid var(--border-warm);
            display: flex;
            flex-direction: column;
            gap: 14px;
            align-items: stretch;
        }

        @media (min-width: 640px) {
            .lesson-cta-bar {
                flex-direction: row;
                align-items: center;
                justify-content: space-between;
            }
        }

        .btn-primary-warm {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 15px 26px;
            border-radius: var(--radius-md);
            background: linear-gradient(135deg, var(--coral), var(--terracotta));
            color: #FFFFFF;
            font-weight: 800;
            font-size: 1rem;
            box-shadow: 0 12px 24px -8px rgba(232, 93, 4, 0.45);
            transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
        }

        .btn-primary-warm:hover {
            transform: translateY(-2px);
            filter: brightness(1.04);
            box-shadow: 0 16px 28px -8px rgba(232, 93, 4, 0.52);
        }

        /* Modale de leçon pendant le quiz */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            z-index: 120;
            background: rgba(43, 30, 22, 0.58);
            backdrop-filter: blur(4px);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 18px;
            overflow-y: auto;
        }

        .modal-backdrop.is-open {
            display: flex;
        }

        .modal-card {
            background: var(--bg-surface);
            border: 2px solid var(--border-warm);
            border-radius: var(--radius-lg);
            max-width: 680px;
            width: 100%;
            max-height: 88vh;
            overflow-y: auto;
            padding: 24px;
            box-shadow: 0 24px 60px rgba(43, 30, 22, 0.35);
        }

        .modal-head {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            padding-bottom: 16px;
            margin-bottom: 18px;
            border-bottom: 1px solid var(--border-warm);
        }

        .modal-close {
            width: 36px;
            height: 36px;
            border-radius: 11px;
            background: var(--bg-warm-tint);
            color: var(--text-primary);
            font-weight: 800;
            font-size: 1.1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background-color 0.2s ease, color 0.2s ease;
        }

        .modal-close:hover {
            background: var(--coral);
            color: #FFFFFF;
        }

        /* =====================================================================
           ÉCRAN 4 : QUIZ
           ===================================================================== */
        .quiz-top-meta {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 14px;
        }

        .quiz-actions-right {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-review-lesson {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 8px 14px;
            border-radius: 999px;
            font-size: 0.8rem;
            font-weight: 800;
            background: #FFF0D6;
            color: var(--terracotta-dark);
            border: 1px solid rgba(255, 158, 68, 0.55);
            transition: background-color 0.2s ease;
        }

        .btn-review-lesson:hover {
            background: #FFE2B3;
        }

        .score-pill {
            font-size: 0.82rem;
            font-weight: 800;
            padding: 8px 14px;
            border-radius: 999px;
            background: var(--bg-surface);
            border: 1px solid var(--border-warm);
            color: var(--text-primary);
        }

        .score-pill strong {
            color: var(--terracotta);
        }

        .progress-wrap {
            margin-bottom: 22px;
        }

        .progress-labels {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            font-size: 0.78rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            color: var(--terracotta-dark);
            margin-bottom: 8px;
        }

        .progress-track {
            width: 100%;
            height: 11px;
            border-radius: 999px;
            background: var(--bg-warm-tint);
            overflow: hidden;
            border: 1px solid var(--border-warm);
        }

        .progress-fill {
            height: 100%;
            border-radius: 999px;
            background: linear-gradient(90deg, var(--coral), var(--apricot), var(--amber));
            transition: width 0.4s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .question-prompt {
            font-size: clamp(1.18rem, 2.5vw, 1.52rem);
            font-weight: 700;
            color: var(--text-primary);
            margin: 0 0 20px;
            line-height: 1.32;
        }

        /* Zone de schéma géométrique SVG */
        .diagram-frame {
            background: var(--bg-cream);
            border: 1.5px solid var(--border-warm);
            border-radius: var(--radius-md);
            padding: 14px 16px 18px;
            margin-bottom: 22px;
        }

        .diagram-bar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            margin-bottom: 10px;
        }

        .diagram-tag {
            font-size: 0.74rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            color: var(--terracotta-dark);
            background: #FFFFFF;
            border: 1px solid var(--border-warm);
            padding: 4px 11px;
            border-radius: 999px;
        }

        .diagram-note {
            font-size: 0.76rem;
            color: var(--text-muted);
            font-weight: 600;
        }

        .diagram-canvas {
            background: #FFFFFF;
            border: 1px solid var(--border-warm);
            border-radius: 14px;
            padding: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .geo-svg {
            width: 100%;
            max-width: 390px;
            height: auto;
            display: block;
        }

        .geo-svg text {
            font-family: 'Plus Jakarta Sans', sans-serif;
            user-select: none;
        }

        /* Propositions de réponse */
        .options-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option-btn {
            width: 100%;
            text-align: left;
            padding: 15px 18px;
            border-radius: var(--radius-md);
            border: 2px solid var(--border-warm);
            background: var(--bg-surface);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 14px;
            transition: transform 0.16s ease, border-color 0.18s ease, background-color 0.18s ease;
        }

        .option-btn:hover:not(:disabled) {
            border-color: var(--apricot);
            background: #FFF9F2;
            transform: translateX(3px);
        }

        .option-btn:disabled {
            cursor: default;
        }

        .option-left {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .option-letter {
            width: 34px;
            height: 34px;
            border-radius: 10px;
            background: var(--bg-warm-tint);
            color: var(--text-primary);
            font-weight: 800;
            font-size: 0.88rem;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .option-text {
            font-size: 0.98rem;
            font-weight: 600;
            line-height: 1.35;
        }

        .option-btn.is-correct {
            border-color: var(--success-border);
            background: var(--success-bg);
            color: var(--success-text);
        }

        .option-btn.is-correct .option-letter {
            background: var(--success-border);
            color: #FFFFFF;
        }

        .option-btn.is-wrong {
            border-color: var(--error-border);
            background: var(--error-bg);
            color: var(--error-text);
        }

        .option-btn.is-wrong .option-letter {
            background: var(--error-border);
            color: #FFFFFF;
        }

        .option-btn.is-dimmed {
            opacity: 0.55;
        }

        /* Encadré de correction immédiate */
        .feedback-box {
            margin-top: 22px;
            padding: 20px;
            border-radius: var(--radius-md);
            border: 2px solid transparent;
        }

        .feedback-box.ok {
            background: var(--success-bg);
            border-color: rgba(16, 185, 129, 0.45);
        }

        .feedback-box.ko {
            background: #FFF7EB;
            border-color: rgba(255, 158, 68, 0.65);
        }

        .feedback-title {
            font-family: 'Fredoka', sans-serif;
            font-size: 1.12rem;
            font-weight: 600;
            margin: 0 0 6px;
        }

        .feedback-box.ok .feedback-title { color: var(--success-text); }
        .feedback-box.ko .feedback-title { color: var(--terracotta-dark); }

        .feedback-text {
            margin: 0;
            font-size: 0.94rem;
            color: var(--text-primary);
        }

        .feedback-actions {
            margin-top: 16px;
            display: flex;
            justify-content: flex-end;
        }

        /* =====================================================================
           ÉCRAN 5 : BILAN FINAL SUR 20
           ===================================================================== */
        .score-banner {
            border-radius: var(--radius-xl);
            background: linear-gradient(135deg, var(--coral) 0%, var(--apricot) 55%, var(--amber) 100%);
            color: #FFFFFF;
            padding: 32px 26px;
            box-shadow: var(--shadow-hero);
            margin-bottom: 30px;
        }

        @media (min-width: 768px) {
            .score-banner {
                padding: 38px 36px;
            }
        }

        .score-banner-top {
            display: flex;
            flex-direction: column;
            gap: 24px;
            align-items: center;
            text-align: center;
        }

        @media (min-width: 768px) {
            .score-banner-top {
                flex-direction: row;
                justify-content: space-between;
                text-align: left;
            }
        }

        .grade-card {
            background: #FFFFFF;
            color: var(--text-primary);
            border-radius: var(--radius-lg);
            padding: 22px 24px;
            min-width: 185px;
            text-align: center;
            box-shadow: 0 14px 28px rgba(43, 30, 22, 0.16);
            flex-shrink: 0;
        }

        .grade-label {
            font-size: 0.74rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--terracotta);
            display: block;
            margin-bottom: 4px;
        }

        .grade-value {
            font-family: 'Fredoka', sans-serif;
            font-size: 2.75rem;
            font-weight: 700;
            line-height: 1;
            color: var(--text-primary);
        }

        .grade-value span {
            font-size: 1.35rem;
            color: var(--text-muted);
        }

        .grade-sub {
            display: inline-block;
            margin-top: 8px;
            font-size: 0.78rem;
            font-weight: 800;
            padding: 4px 11px;
            border-radius: 999px;
            background: var(--bg-warm-tint);
            color: var(--terracotta-dark);
        }

        .score-actions {
            margin-top: 26px;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.28);
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
        }

        @media (min-width: 768px) {
            .score-actions {
                justify-content: flex-start;
            }
        }

        .btn-white-action {
            padding: 11px 18px;
            border-radius: var(--radius-sm);
            background: #FFFFFF;
            color: var(--text-primary);
            font-weight: 800;
            font-size: 0.88rem;
            box-shadow: 0 6px 16px rgba(43, 30, 22, 0.12);
            transition: transform 0.18s ease;
        }

        .btn-white-action:hover {
            transform: translateY(-2px);
        }

        .btn-translucent-action {
            padding: 11px 18px;
            border-radius: var(--radius-sm);
            background: rgba(255, 255, 255, 0.2);
            color: #FFFFFF;
            font-weight: 700;
            font-size: 0.88rem;
            backdrop-filter: blur(4px);
            transition: background-color 0.18s ease;
        }

        .btn-translucent-action:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .review-heading-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            margin-bottom: 16px;
            flex-wrap: wrap;
        }

        .review-list {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .review-item {
            background: var(--bg-surface);
            border: 1.5px solid var(--border-warm);
            border-left-width: 5px;
            border-radius: var(--radius-md);
            padding: 20px 22px;
            box-shadow: var(--shadow-soft);
        }

        .review-item.ok {
            border-left-color: var(--success-border);
        }

        .review-item.ko {
            border-left-color: var(--coral);
        }

        .review-q-title {
            font-size: 1.05rem;
            font-weight: 700;
            color: var(--text-primary);
            margin: 10px 0 14px;
        }

        .review-answers-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 10px;
            margin-bottom: 14px;
        }

        @media (min-width: 640px) {
            .review-answers-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        .ans-box {
            padding: 12px 14px;
            border-radius: var(--radius-sm);
            font-size: 0.88rem;
        }

        .ans-box.user-ok {
            background: var(--success-bg);
            border: 1px solid rgba(16, 185, 129, 0.4);
            color: var(--success-text);
        }

        .ans-box.user-ko {
            background: var(--error-bg);
            border: 1px solid rgba(255, 107, 107, 0.45);
            color: var(--error-text);
        }

        .ans-box.right-ans {
            background: #FFF7EC;
            border: 1px solid rgba(255, 158, 68, 0.55);
            color: var(--text-primary);
        }

        .ans-box small {
            display: block;
            font-size: 0.74rem;
            font-weight: 800;
            text-transform: uppercase;
            opacity: 0.8;
            margin-bottom: 3px;
        }

        .review-exp {
            background: var(--bg-cream);
            border-radius: var(--radius-sm);
            padding: 13px 15px;
            font-size: 0.89rem;
            color: var(--text-primary);
        }

        .review-exp strong {
            color: var(--terracotta-dark);
        }
    </style>
</head>
<body>
    <!-- Canvas de célébration par confettis -->
    <canvas id="confetti-canvas" aria-hidden="true"></canvas>

    <div class="app-shell">
        <!-- En-tête de navigation -->
        <header class="topbar">
            <div class="topbar-inner">
                <button type="button" class="brand-btn" onclick="goHome()">
                    <span class="brand-mark" aria-hidden="true">
                        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path>
                            <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"></path>
                        </svg>
                    </span>
                    <span>
                        <span class="brand-title">Objectif Brevet</span>
                        <span class="brand-sub">Espace d'Elliot • 3ème</span>
                    </span>
                </button>

                <div class="topbar-right">
                    <span id="breadcrumb" class="breadcrumb-pill">Accueil</span>
                    <button type="button" id="btn-home" class="btn-home-top" onclick="goHome()" style="display: none;">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                            <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path>
                            <polyline points="9 22 9 12 15 12 15 22"></polyline>
                        </svg>
                        <span>Accueil</span>
                    </button>
                </div>
            </div>
        </header>

        <!-- Zone principale dynamique -->
        <main id="main-view" class="main-content" role="main"></main>

        <!-- Pied de page -->
        <footer class="footer">
            <strong>Objectif Brevet — Espace d'Elliot</strong> • Préparation 3ème (Mathématiques &amp; Grammaire)
        </footer>
    </div>

    <!-- Modale "Revoir la leçon" accessible pendant un quiz -->
    <div id="lesson-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modal-lesson-title" onclick="handleBackdropClick(event)">
        <div class="modal-card anim-modal">
            <div class="modal-head">
                <div>
                    <span class="lesson-kicker">Aide-mémoire • Fiche de leçon</span>
                    <h2 id="modal-lesson-title" class="page-title" style="font-size: 1.4rem; margin: 0;">Leçon</h2>
                </div>
                <button type="button" class="modal-close" onclick="closeLessonModal()" aria-label="Fermer la leçon">✕</button>
            </div>
            <div id="modal-lesson-content" class="lesson-blocks"></div>
            <div class="feedback-actions">
                <button type="button" class="btn-primary-warm" onclick="closeLessonModal()">Continuer le quiz</button>
            </div>
        </div>
    </div>

    <script>
        /* =====================================================================
           MOTEUR DE CONFETTIS (RESPECTE PREFERS-REDUCED-MOTION)
           ===================================================================== */
        function triggerConfetti(amount = 55) {
            if (window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
                return;
            }
            const canvas = document.getElementById('confetti-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;

            const palette = ['#FF6B6B', '#FF9E44', '#FFB703', '#E85D04', '#FF8FA3', '#FFD166'];
            const particles = Array.from({ length: amount }, () => ({
                x: Math.random() * canvas.width,
                y: -20 - Math.random() * 140,
                w: 7 + Math.random() * 7,
                h: 5 + Math.random() * 5,
                color: palette[Math.floor(Math.random() * palette.length)],
                vx: (Math.random() - 0.5) * 4.5,
                vy: 2.8 + Math.random() * 4.2,
                angle: Math.random() * Math.PI * 2,
                vAngle: (Math.random() - 0.5) * 0.22
            }));

            let frame = 0;
            const maxFrames = 95;

            function step() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                const alpha = Math.max(0, 1 - frame / maxFrames);

                for (const p of particles) {
                    p.x += p.vx;
                    p.y += p.vy;
                    p.angle += p.vAngle;

                    ctx.save();
                    ctx.globalAlpha = alpha;
                    ctx.translate(p.x, p.y);
                    ctx.rotate(p.angle);
                    ctx.fillStyle = p.color;
                    ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
                    ctx.restore();
                }

                frame += 1;
                if (frame < maxFrames) {
                    requestAnimationFrame(step);
                } else {
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                }
            }

            requestAnimationFrame(step);
        }

        /* =====================================================================
           SCHÉMAS GÉOMÉTRIQUES SVG VECTORIELS ANNOTÉS
           ===================================================================== */
        function getDiagramSVG(id) {
            const svgs = {
                /* --- 1. THÉORÈME DE PYTHAGORE --- */
                pythagore_ref: `
                    <svg viewBox="0 0 380 195" class="geo-svg" aria-label="Triangle rectangle ABC en A avec hypoténuse BC">
                        <polygon points="95,155 295,155 95,35" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.4" stroke-linejoin="round"/>
                        <polyline points="95,137 113,137 113,155" fill="none" stroke="#E85D04" stroke-width="2.4"/>
                        <text x="82" y="162" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">A</text>
                        <text x="308" y="162" text-anchor="start" font-size="14" font-weight="800" fill="#2B1E16">B</text>
                        <text x="84" y="30" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">C</text>
                        <text x="84" y="98" text-anchor="end" font-size="12" font-weight="700" fill="#6E5849">côté AC</text>
                        <text x="195" y="173" text-anchor="middle" font-size="12" font-weight="700" fill="#6E5849">côté AB</text>
                        <text x="206" y="84" text-anchor="start" font-size="12.5" font-weight="800" fill="#E85D04">BC (hypoténuse)</text>
                        <text x="195" y="190" text-anchor="middle" font-size="12" font-weight="800" fill="#2B1E16">BC² = AB² + AC²</text>
                    </svg>`,

                pythagore_q1: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Triangle ABC rectangle en A, AB = 8 cm, AC = 6 cm, BC inconnu">
                        <polygon points="95,152 290,152 95,38" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.4" stroke-linejoin="round"/>
                        <polyline points="95,134 113,134 113,152" fill="none" stroke="#E85D04" stroke-width="2.4"/>
                        <text x="82" y="158" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">A</text>
                        <text x="303" y="158" text-anchor="start" font-size="14" font-weight="800" fill="#2B1E16">B</text>
                        <text x="84" y="34" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">C</text>
                        <text x="84" y="98" text-anchor="end" font-size="12.5" font-weight="700" fill="#2B1E16">AC = 6 cm</text>
                        <text x="192" y="170" text-anchor="middle" font-size="12.5" font-weight="700" fill="#2B1E16">AB = 8 cm</text>
                        <text x="206" y="85" text-anchor="start" font-size="13" font-weight="800" fill="#E85D04">BC = ? cm</text>
                    </svg>`,

                pythagore_q2: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Triangle DEF rectangle en D, DE = 12 cm, EF = 13 cm, DF inconnu">
                        <polygon points="95,152 290,152 95,38" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.4" stroke-linejoin="round"/>
                        <polyline points="95,134 113,134 113,152" fill="none" stroke="#E85D04" stroke-width="2.4"/>
                        <text x="82" y="158" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">D</text>
                        <text x="303" y="158" text-anchor="start" font-size="14" font-weight="800" fill="#2B1E16">E</text>
                        <text x="84" y="34" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">F</text>
                        <text x="84" y="98" text-anchor="end" font-size="13" font-weight="800" fill="#E85D04">DF = ? cm</text>
                        <text x="192" y="170" text-anchor="middle" font-size="12.5" font-weight="700" fill="#2B1E16">DE = 12 cm</text>
                        <text x="206" y="85" text-anchor="start" font-size="12.5" font-weight="700" fill="#2B1E16">EF = 13 cm</text>
                    </svg>`,

                pythagore_q3: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Triangle RST avec côtés 3 cm, 4 cm et 5 cm">
                        <polygon points="100,148 280,148 125,42" fill="#FFF8E1" stroke="#2B1E16" stroke-width="2.4" stroke-linejoin="round"/>
                        <text x="87" y="154" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">R</text>
                        <text x="293" y="154" text-anchor="start" font-size="14" font-weight="800" fill="#2B1E16">S</text>
                        <text x="125" y="32" text-anchor="middle" font-size="14" font-weight="800" fill="#2B1E16">T</text>
                        <text x="100" y="94" text-anchor="end" font-size="12.5" font-weight="700" fill="#2B1E16">RT = 3 cm</text>
                        <text x="190" y="167" text-anchor="middle" font-size="12.5" font-weight="700" fill="#2B1E16">RS = 4 cm</text>
                        <text x="216" y="88" text-anchor="start" font-size="12.5" font-weight="800" fill="#E85D04">ST = 5 cm</text>
                        <text x="190" y="185" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">Test de la réciproque en R</text>
                    </svg>`,

                pythagore_q4: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Triangle MNP avec MP = 5 cm, NP = 7 cm, MN = 9 cm">
                        <polygon points="82,148 298,148 142,44" fill="#FFF1F2" stroke="#2B1E16" stroke-width="2.4" stroke-linejoin="round"/>
                        <text x="69" y="154" text-anchor="end" font-size="14" font-weight="800" fill="#2B1E16">M</text>
                        <text x="311" y="154" text-anchor="start" font-size="14" font-weight="800" fill="#2B1E16">N</text>
                        <text x="142" y="34" text-anchor="middle" font-size="14" font-weight="800" fill="#2B1E16">P</text>
                        <text x="102" y="94" text-anchor="end" font-size="12" font-weight="700" fill="#2B1E16">MP = 5 cm</text>
                        <text x="190" y="167" text-anchor="middle" font-size="12.5" font-weight="800" fill="#E85D04">MN = 9 cm</text>
                        <text x="232" y="88" text-anchor="start" font-size="12" font-weight="700" fill="#2B1E16">NP = 7 cm</text>
                        <text x="190" y="185" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">5² + 7² = 74  ≠  9² = 81</text>
                    </svg>`,

                pythagore_q5: `
                    <svg viewBox="0 0 380 195" class="geo-svg" aria-label="Échelle de 2,5 m appuyée contre un mur à 1,5 m du pied">
                        <line x1="45" y1="158" x2="335" y2="158" stroke="#2B1E16" stroke-width="3"/>
                        <rect x="88" y="26" width="16" height="132" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <polyline points="104,142 120,142 120,158" fill="none" stroke="#E85D04" stroke-width="2.2"/>
                        <line x1="104" y1="44" x2="255" y2="158" stroke="#FF6B6B" stroke-width="4" stroke-linecap="round"/>
                        <line x1="134" y1="67" x2="128" y2="75" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="166" y1="91" x2="160" y2="99" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="198" y1="115" x2="192" y2="123" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="230" y1="139" x2="224" y2="147" stroke="#2B1E16" stroke-width="2"/>
                        <text x="78" y="98" text-anchor="end" font-size="12.5" font-weight="800" fill="#E85D04">hauteur h = ?</text>
                        <text x="180" y="176" text-anchor="middle" font-size="12" font-weight="700" fill="#2B1E16">sol : 1,5 m</text>
                        <text x="198" y="92" text-anchor="start" font-size="12.5" font-weight="800" fill="#2B1E16">échelle : 2,5 m</text>
                    </svg>`,

                /* --- 2. THÉORÈME DE THALÈS --- */
                thales_ref: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Configuration de Thalès dans le triangle ABC avec MN parallèle à BC">
                        <polygon points="190,22 72,162 308,162" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <line x1="149" y1="71" x2="231" y2="71" stroke="#E85D04" stroke-width="2.6"/>
                        <circle cx="190" cy="22" r="3.5" fill="#2B1E16"/>
                        <circle cx="72" cy="162" r="3.5" fill="#2B1E16"/>
                        <circle cx="308" cy="162" r="3.5" fill="#2B1E16"/>
                        <circle cx="149" cy="71" r="3.5" fill="#E85D04"/>
                        <circle cx="231" cy="71" r="3.5" fill="#E85D04"/>
                        <text x="190" y="14" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">A</text>
                        <text x="56" y="168" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">B</text>
                        <text x="324" y="168" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">C</text>
                        <text x="135" y="73" text-anchor="end" font-size="13" font-weight="800" fill="#E85D04">M</text>
                        <text x="245" y="73" text-anchor="start" font-size="13" font-weight="800" fill="#E85D04">N</text>
                        <text x="190" y="182" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">AM / AB = AN / AC = MN / BC</text>
                    </svg>`,

                thales_q1: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Triangle ABC avec MN parallèle à BC, AM = 3 cm, AB = 9 cm, AN = 4 cm">
                        <polygon points="190,22 72,162 308,162" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <line x1="149" y1="71" x2="231" y2="71" stroke="#E85D04" stroke-width="2.6"/>
                        <text x="190" y="14" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">A</text>
                        <text x="56" y="168" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">B</text>
                        <text x="324" y="168" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">C</text>
                        <text x="135" y="73" text-anchor="end" font-size="13" font-weight="800" fill="#E85D04">M</text>
                        <text x="245" y="73" text-anchor="start" font-size="13" font-weight="800" fill="#E85D04">N</text>
                        <text x="158" y="46" text-anchor="end" font-size="11.5" font-weight="700" fill="#2B1E16">AM = 3</text>
                        <text x="222" y="46" text-anchor="start" font-size="11.5" font-weight="700" fill="#2B1E16">AN = 4</text>
                        <text x="108" y="112" text-anchor="end" font-size="11.5" font-weight="700" fill="#2B1E16">AB = 9</text>
                        <text x="274" y="112" text-anchor="start" font-size="12" font-weight="800" fill="#E85D04">AC = ?</text>
                        <text x="190" y="182" text-anchor="middle" font-size="11" font-weight="800" fill="#E85D04">(MN) // (BC)</text>
                    </svg>`,

                thales_q2: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Droites sécantes en A coupant AM, AB et AN, AC">
                        <line x1="70" y1="158" x2="190" y2="24" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="310" y1="158" x2="190" y2="24" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="125" y1="78" x2="255" y2="78" stroke="#E85D04" stroke-width="2.3" stroke-dasharray="5,3"/>
                        <line x1="65" y1="144" x2="315" y2="144" stroke="#2B1E16" stroke-width="2.2"/>
                        <text x="190" y="15" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">A</text>
                        <text x="128" y="73" text-anchor="end" font-size="13" font-weight="800" fill="#E85D04">M</text>
                        <text x="68" y="140" text-anchor="end" font-size="13" font-weight="800" fill="#2B1E16">B</text>
                        <text x="252" y="73" text-anchor="start" font-size="13" font-weight="800" fill="#E85D04">N</text>
                        <text x="312" y="140" text-anchor="start" font-size="13" font-weight="800" fill="#2B1E16">C</text>
                        <text x="190" y="175" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">AM / AB = AN / AC • Et l'ordre des points ?</text>
                    </svg>`,

                thales_q3: `
                    <svg viewBox="0 0 380 190" class="geo-svg" aria-label="Configuration papillon sécante en O avec OA/OB = 0,4 et OC/OD = 0,45">
                        <polygon points="190,94 132,32 254,32" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2"/>
                        <polygon points="190,94 276,162 104,162" fill="#FFE8CC" stroke="#2B1E16" stroke-width="2"/>
                        <circle cx="190" cy="94" r="4" fill="#E85D04"/>
                        <text x="206" y="98" font-size="13.5" font-weight="800" fill="#E85D04">O</text>
                        <text x="122" y="28" text-anchor="end" font-size="13" font-weight="800" fill="#2B1E16">A</text>
                        <text x="264" y="28" text-anchor="start" font-size="13" font-weight="800" fill="#2B1E16">C</text>
                        <text x="288" y="167" text-anchor="start" font-size="13" font-weight="800" fill="#2B1E16">B</text>
                        <text x="92" y="167" text-anchor="end" font-size="13" font-weight="800" fill="#2B1E16">D</text>
                        <text x="190" y="183" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">OA / OB = 0,4   ≠   OC / OD = 0,45</text>
                    </svg>`,

                thales_q4: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Agrandissement d'un côté de 5 cm avec un rapport k = 3">
                        <polygon points="52,130 116,130 88,78" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2"/>
                        <text x="84" y="148" text-anchor="middle" font-size="12" font-weight="700" fill="#2B1E16">5 cm</text>
                        <line x1="142" y1="104" x2="204" y2="104" stroke="#E85D04" stroke-width="2.5"/>
                        <polygon points="204,99 214,104 204,109" fill="#E85D04"/>
                        <text x="178" y="92" text-anchor="middle" font-size="12" font-weight="800" fill="#E85D04">k = 3</text>
                        <polygon points="232,146 346,146 298,34" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2.2"/>
                        <text x="289" y="164" text-anchor="middle" font-size="12.5" font-weight="800" fill="#E85D04">? cm</text>
                    </svg>`,

                thales_q5: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Carré d'aire A agrandi avec longueurs multipliées par 2">
                        <rect x="48" y="76" width="50" height="50" rx="4" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <text x="73" y="105" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2B1E16">Aire A</text>
                        <text x="73" y="143" text-anchor="middle" font-size="11" font-weight="700" fill="#6E5849">côté c</text>
                        <line x1="120" y1="101" x2="180" y2="101" stroke="#E85D04" stroke-width="2.5"/>
                        <polygon points="180,96 190,101 180,106" fill="#E85D04"/>
                        <text x="155" y="88" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">longueurs × 2</text>
                        <rect x="210" y="44" width="100" height="100" rx="6" fill="#FFB703" fill-opacity="0.45" stroke="#2B1E16" stroke-width="2.2"/>
                        <line x1="260" y1="44" x2="260" y2="144" stroke="#2B1E16" stroke-width="1.2" stroke-dasharray="4,3"/>
                        <line x1="210" y1="94" x2="310" y2="94" stroke="#2B1E16" stroke-width="1.2" stroke-dasharray="4,3"/>
                        <text x="260" y="162" text-anchor="middle" font-size="12" font-weight="800" fill="#E85D04">nouvelle aire = ?</text>
                    </svg>`,

                /* --- 3. TRIGONOMÉTRIE --- */
                trigo_ref: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Côté opposé, côté adjacent et hypoténuse par rapport à l'angle alpha">
                        <polygon points="72,150 298,150 72,36" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <polyline points="72,134 88,134 88,150" fill="none" stroke="#E85D04" stroke-width="2.2"/>
                        <path d="M258,150 A40,40 0 0,1 263,132" fill="none" stroke="#FF6B6B" stroke-width="2.5"/>
                        <text x="246" y="142" text-anchor="end" font-size="13.5" font-weight="800" fill="#E85D04">α</text>
                        <text x="62" y="96" text-anchor="end" font-size="11.5" font-weight="800" fill="#E85D04">Opposé</text>
                        <text x="185" y="168" text-anchor="middle" font-size="11.5" font-weight="800" fill="#B46900">Adjacent</text>
                        <text x="202" y="82" text-anchor="start" font-size="11.5" font-weight="800" fill="#2B1E16">Hypoténuse</text>
                    </svg>`,

                trigo_q1: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Triangle rectangle avec angle alpha, opposé, adjacent et hypoténuse">
                        <polygon points="72,150 298,150 72,36" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <polyline points="72,134 88,134 88,150" fill="none" stroke="#E85D04" stroke-width="2.2"/>
                        <path d="M258,150 A40,40 0 0,1 263,132" fill="none" stroke="#E85D04" stroke-width="2.5"/>
                        <text x="246" y="142" text-anchor="end" font-size="13.5" font-weight="800" fill="#E85D04">α</text>
                        <text x="185" y="170" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2B1E16">CAH • SOH • TOA</text>
                    </svg>`,

                trigo_q2: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Triangle ABC rectangle en A, angle en B">
                        <polygon points="82,148 292,148 82,38" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <polyline points="82,132 98,132 98,148" fill="none" stroke="#E85D04" stroke-width="2.2"/>
                        <path d="M254,148 A38,38 0 0,1 259,130" fill="none" stroke="#E85D04" stroke-width="2.5"/>
                        <text x="68" y="155" text-anchor="end" font-size="13.5" font-weight="800" fill="#2B1E16">A</text>
                        <text x="305" y="155" text-anchor="start" font-size="13.5" font-weight="800" fill="#E85D04">B</text>
                        <text x="72" y="34" text-anchor="end" font-size="13.5" font-weight="800" fill="#2B1E16">C</text>
                        <text x="187" y="172" text-anchor="middle" font-size="12" font-weight="800" fill="#E85D04">sin(ABC) = ?</text>
                    </svg>`,

                trigo_q3: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Triangle rectangle avec adjacent = 5 cm et hypoténuse = 10 cm">
                        <polygon points="82,148 296,148 82,42" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <polyline points="82,132 98,132 98,148" fill="none" stroke="#E85D04" stroke-width="2.2"/>
                        <path d="M256,148 A40,40 0 0,1 261,130" fill="none" stroke="#FF6B6B" stroke-width="2.5"/>
                        <text x="244" y="142" text-anchor="end" font-size="13" font-weight="800" fill="#E85D04">α = ?</text>
                        <text x="189" y="167" text-anchor="middle" font-size="12" font-weight="700" fill="#2B1E16">Adjacent = 5 cm</text>
                        <text x="202" y="85" text-anchor="start" font-size="12" font-weight="700" fill="#2B1E16">Hypoténuse = 10 cm</text>
                    </svg>`,

                trigo_q4: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Triangle rectangle avec angle aigu x">
                        <polygon points="92,140 288,140 92,40" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2"/>
                        <polyline points="92,125 107,125 107,140" fill="none" stroke="#E85D04" stroke-width="2"/>
                        <path d="M253,140 A35,35 0 0,1 258,123" fill="none" stroke="#E85D04" stroke-width="2.5"/>
                        <text x="241" y="134" text-anchor="end" font-size="13" font-weight="800" fill="#E85D04">x</text>
                        <text x="190" y="162" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">Angle aigu x (0° &lt; x &lt; 90°)</text>
                    </svg>`,

                trigo_q5: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Triangle rectangle avec angle de 45 degrés et opposé de 7 cm">
                        <polygon points="112,148 268,148 112,35" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2"/>
                        <polyline points="112,132 128,132 128,148" fill="none" stroke="#E85D04" stroke-width="2"/>
                        <path d="M235,148 A33,33 0 0,1 242,128" fill="none" stroke="#E85D04" stroke-width="2.2"/>
                        <text x="227" y="141" text-anchor="end" font-size="12" font-weight="800" fill="#E85D04">45°</text>
                        <text x="102" y="95" text-anchor="end" font-size="12" font-weight="700" fill="#2B1E16">Opposé = 7 cm</text>
                        <text x="190" y="167" text-anchor="middle" font-size="12.5" font-weight="800" fill="#E85D04">Adjacent = ? cm</text>
                    </svg>`,

                /* --- 4. GÉOMÉTRIE DANS L'ESPACE --- */
                espace_ref: `
                    <svg viewBox="0 0 380 180" class="geo-svg" aria-label="Boule de centre O et de rayon R">
                        <defs>
                            <radialGradient id="bouleGrad" cx="35%" cy="35%" r="65%">
                                <stop offset="0%" stop-color="#FFFBF5"/>
                                <stop offset="65%" stop-color="#FFD6A5"/>
                                <stop offset="100%" stop-color="#FF9E44"/>
                            </radialGradient>
                        </defs>
                        <circle cx="190" cy="88" r="66" fill="url(#bouleGrad)" stroke="#2B1E16" stroke-width="2.2"/>
                        <ellipse cx="190" cy="88" rx="66" ry="19" fill="none" stroke="#2B1E16" stroke-width="1.5" stroke-dasharray="5,4"/>
                        <circle cx="190" cy="88" r="3.5" fill="#2B1E16"/>
                        <line x1="190" y1="88" x2="256" y2="88" stroke="#E85D04" stroke-width="2.4"/>
                        <text x="181" y="82" font-size="12" font-weight="800" fill="#2B1E16">O</text>
                        <text x="223" y="81" text-anchor="middle" font-size="13" font-weight="800" fill="#E85D04">R</text>
                        <text x="190" y="172" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">Volume boule = (4/3) × π × R³</text>
                    </svg>`,

                espace_q1: `
                    <svg viewBox="0 0 380 180" class="geo-svg" aria-label="Boule de rayon R">
                        <circle cx="190" cy="88" r="64" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2"/>
                        <ellipse cx="190" cy="88" rx="64" ry="18" fill="none" stroke="#2B1E16" stroke-width="1.5" stroke-dasharray="5,4"/>
                        <line x1="190" y1="88" x2="254" y2="88" stroke="#E85D04" stroke-width="2.4"/>
                        <text x="222" y="81" text-anchor="middle" font-size="13" font-weight="800" fill="#E85D04">Rayon R</text>
                        <text x="190" y="172" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">Formule du volume ?</text>
                    </svg>`,

                espace_q2: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Section d'une sphère par un plan">
                        <circle cx="190" cy="92" r="68" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2"/>
                        <polygon points="82,68 268,68 298,50 112,50" fill="#FF9E44" fill-opacity="0.2" stroke="#E85D04" stroke-width="1.5"/>
                        <ellipse cx="190" cy="60" rx="60" ry="14" fill="#FFB703" fill-opacity="0.45" stroke="#E85D04" stroke-width="2.2"/>
                        <text x="190" y="176" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">Section d'une sphère par un plan</text>
                    </svg>`,

                espace_q3: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Section d'un cylindre parallèlement à son axe">
                        <ellipse cx="190" cy="36" rx="54" ry="14" fill="#FFE8CC" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="136" y1="36" x2="136" y2="144" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="244" y1="36" x2="244" y2="144" stroke="#2B1E16" stroke-width="2"/>
                        <path d="M136,144 A54,14 0 0,0 244,144" fill="none" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="190" y1="20" x2="190" y2="160" stroke="#E85D04" stroke-width="1.4" stroke-dasharray="5,3"/>
                        <rect x="158" y="45" width="64" height="108" fill="#FF6B6B" fill-opacity="0.22" stroke="#E85D04" stroke-width="2.2"/>
                        <text x="190" y="176" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">Coupe parallèle à l'axe</text>
                    </svg>`,

                espace_q4: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Cône et pyramide de hauteur h">
                        <line x1="128" y1="32" x2="80" y2="140" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="128" y1="32" x2="176" y2="140" stroke="#2B1E16" stroke-width="2"/>
                        <ellipse cx="128" cy="140" rx="48" ry="13" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="128" y1="32" x2="128" y2="140" stroke="#E85D04" stroke-width="1.8" stroke-dasharray="4,3"/>
                        <text x="134" y="95" font-size="12" font-weight="800" fill="#E85D04">h</text>
                        <text x="128" y="170" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2B1E16">Cône</text>

                        <polygon points="262,32 212,135 252,152 312,135" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2" stroke-linejoin="round"/>
                        <line x1="262" y1="32" x2="252" y2="152" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="262" y1="32" x2="262" y2="138" stroke="#E85D04" stroke-width="1.8" stroke-dasharray="4,3"/>
                        <text x="268" y="95" font-size="12" font-weight="800" fill="#E85D04">h</text>
                        <text x="262" y="170" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2B1E16">Pyramide</text>
                    </svg>`,

                espace_q5: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Cube d'arête 1 dm soit 10 cm">
                        <rect x="128" y="55" width="84" height="84" fill="#FFD6A5" fill-opacity="0.65" stroke="#2B1E16" stroke-width="2.2"/>
                        <polygon points="128,55 162,30 246,30 212,55" fill="#FFE8CC" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <polygon points="212,55 246,30 246,114 212,139" fill="#FFB703" fill-opacity="0.45" stroke="#2B1E16" stroke-width="2.2" stroke-linejoin="round"/>
                        <text x="170" y="156" text-anchor="middle" font-size="11.5" font-weight="700" fill="#2B1E16">1 dm (10 cm)</text>
                        <text x="116" y="102" text-anchor="end" font-size="11.5" font-weight="700" fill="#2B1E16">1 dm</text>
                        <text x="190" y="175" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">1 dm³ = ? Litre</text>
                    </svg>`,

                /* --- 5. TRANSFORMATIONS & HOMOTHÉTIES --- */
                transfo_ref: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Homothétie de centre O et rapport négatif">
                        <line x1="75" y1="50" x2="305" y2="138" stroke="#FF9E44" stroke-width="1.3" stroke-dasharray="4,4"/>
                        <line x1="96" y1="125" x2="284" y2="62" stroke="#FF9E44" stroke-width="1.3" stroke-dasharray="4,4"/>
                        <polygon points="75,50 122,65 96,125" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <text x="95" y="85" font-size="12" font-weight="800" fill="#2B1E16">F</text>
                        <circle cx="180" cy="90" r="4.5" fill="#E85D04"/>
                        <text x="180" y="78" text-anchor="middle" font-size="13.5" font-weight="800" fill="#E85D04">O</text>
                        <polygon points="305,138 248,120 284,62" fill="#FFB703" fill-opacity="0.55" stroke="#2B1E16" stroke-width="2.2"/>
                        <text x="278" y="112" font-size="12" font-weight="800" fill="#2B1E16">F'</text>
                        <text x="190" y="172" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">Homothétie de centre O et de rapport k</text>
                    </svg>`,

                transfo_q1: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Figure F agrandie et inversée de l'autre côté de O">
                        <line x1="75" y1="50" x2="305" y2="138" stroke="#FF9E44" stroke-width="1.3" stroke-dasharray="4,4"/>
                        <polygon points="75,50 122,65 96,125" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <text x="95" y="85" font-size="12" font-weight="800" fill="#2B1E16">F</text>
                        <circle cx="180" cy="90" r="4.5" fill="#E85D04"/>
                        <text x="180" y="78" text-anchor="middle" font-size="13.5" font-weight="800" fill="#E85D04">O</text>
                        <polygon points="305,138 248,120 284,62" fill="#FFB703" fill-opacity="0.55" stroke="#2B1E16" stroke-width="2.2"/>
                        <text x="278" y="112" font-size="12" font-weight="800" fill="#2B1E16">F'</text>
                        <text x="190" y="172" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">F' plus grande et inversée par rapport à O</text>
                    </svg>`,

                transfo_q2: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Points alignés O, A, A' avec OA = 4 cm et rapport k = 2,5">
                        <circle cx="62" cy="90" r="4" fill="#2B1E16"/>
                        <text x="62" y="77" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">O</text>
                        <line x1="62" y1="90" x2="318" y2="90" stroke="#2B1E16" stroke-width="2"/>
                        <circle cx="164" cy="90" r="3.5" fill="#E85D04"/>
                        <text x="164" y="77" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">A</text>
                        <circle cx="318" cy="90" r="4.5" fill="#E85D04"/>
                        <text x="318" y="77" text-anchor="middle" font-size="13.5" font-weight="800" fill="#E85D04">A'</text>
                        <text x="113" y="112" text-anchor="middle" font-size="11.5" font-weight="700" fill="#2B1E16">OA = 4 cm</text>
                        <text x="190" y="138" text-anchor="middle" font-size="12.5" font-weight="800" fill="#E85D04">OA' = ?  (rapport k = 2,5)</text>
                    </svg>`,

                transfo_q3: `
                    <svg viewBox="0 0 380 185" class="geo-svg" aria-label="Rotation de centre O et d'angle 90 degrés envoyant A sur A'">
                        <circle cx="190" cy="115" r="4" fill="#2B1E16"/>
                        <text x="190" y="134" text-anchor="middle" font-size="13.5" font-weight="800" fill="#2B1E16">O</text>
                        <line x1="190" y1="115" x2="275" y2="115" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="190" y1="115" x2="190" y2="30" stroke="#E85D04" stroke-width="2.2"/>
                        <polyline points="190,99 206,99 206,115" fill="none" stroke="#E85D04" stroke-width="1.8"/>
                        <path d="M245,115 A55,55 0 0,0 190,60" fill="none" stroke="#E85D04" stroke-width="2.5"/>
                        <polygon points="190,54 184,64 196,64" fill="#E85D04"/>
                        <text x="286" y="119" font-size="13.5" font-weight="800" fill="#2B1E16">A</text>
                        <text x="190" y="21" text-anchor="middle" font-size="13.5" font-weight="800" fill="#E85D04">A'</text>
                        <text x="242" y="75" font-size="12" font-weight="800" fill="#E85D04">90°</text>
                    </svg>`,

                transfo_q4: `
                    <svg viewBox="0 0 380 180" class="geo-svg" aria-label="Symétrie centrale de centre O">
                        <polygon points="82,55 142,45 112,105" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <circle cx="190" cy="95" r="4.5" fill="#E85D04"/>
                        <text x="190" y="82" text-anchor="middle" font-size="13.5" font-weight="800" fill="#E85D04">O</text>
                        <polygon points="298,135 238,145 268,85" fill="#FFB703" fill-opacity="0.5" stroke="#2B1E16" stroke-width="2"/>
                        <line x1="112" y1="105" x2="268" y2="85" stroke="#E85D04" stroke-width="1.5" stroke-dasharray="4,3"/>
                        <text x="190" y="170" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">Symétrie centrale de centre O</text>
                    </svg>`,

                transfo_q5: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Conservation de l'angle de 60 degrés par homothétie">
                        <polygon points="75,130 145,130 110,65" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2"/>
                        <text x="110" y="114" text-anchor="middle" font-size="11.5" font-weight="700" fill="#2B1E16">60°</text>
                        <line x1="168" y1="100" x2="218" y2="100" stroke="#E85D04" stroke-width="2.5"/>
                        <polygon points="218,95 228,100 218,105" fill="#E85D04"/>
                        <text x="193" y="88" text-anchor="middle" font-size="11.5" font-weight="800" fill="#E85D04">k = 2</text>
                        <polygon points="242,145 342,145 292,52" fill="#FFD6A5" stroke="#2B1E16" stroke-width="2"/>
                        <text x="292" y="126" text-anchor="middle" font-size="12" font-weight="800" fill="#E85D04">angle = ?</text>
                    </svg>`,

                /* --- 6. GRANDEURS & MESURES (GÉOMÉTRIE) --- */
                grandeurs_ref: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Rectangle de longueur 12 cm et largeur 5 cm">
                        <rect x="95" y="42" width="190" height="82" rx="4" fill="#FFF4E6" stroke="#2B1E16" stroke-width="2.2"/>
                        <text x="190" y="30" text-anchor="middle" font-size="12.5" font-weight="800" fill="#2B1E16">Longueur L = 12 cm</text>
                        <text x="84" y="88" text-anchor="end" font-size="12.5" font-weight="800" fill="#E85D04">l = 5 cm</text>
                        <text x="190" y="88" text-anchor="middle" font-size="12" font-weight="700" fill="#6E5849">Périmètre = 2 × (L + l)</text>
                        <text x="190" y="152" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">Aire = L × l  •  Vitesse v = d / t</text>
                    </svg>`,

                grandeurs_q3: `
                    <svg viewBox="0 0 380 180" class="geo-svg" aria-label="Disque de diamètre 10 cm, rayon 5 cm">
                        <circle cx="190" cy="86" r="56" fill="#FFD6A5" fill-opacity="0.55" stroke="#2B1E16" stroke-width="2.2"/>
                        <line x1="134" y1="86" x2="246" y2="86" stroke="#E85D04" stroke-width="2.2"/>
                        <circle cx="190" cy="86" r="3.5" fill="#2B1E16"/>
                        <text x="190" y="76" text-anchor="middle" font-size="12" font-weight="800" fill="#E85D04">diamètre = 10 cm (R = 5 cm)</text>
                        <text x="190" y="164" text-anchor="middle" font-size="11.5" font-weight="800" fill="#2B1E16">Aire du disque = π × R²</text>
                    </svg>`,

                grandeurs_q5: `
                    <svg viewBox="0 0 380 175" class="geo-svg" aria-label="Terrain rectangulaire de 40 m sur 25 m">
                        <rect x="85" y="42" width="210" height="82" rx="4" fill="#FFF8E1" stroke="#2B1E16" stroke-width="2.2"/>
                        <text x="190" y="30" text-anchor="middle" font-size="12.5" font-weight="800" fill="#2B1E16">40 m</text>
                        <text x="74" y="88" text-anchor="end" font-size="12.5" font-weight="800" fill="#E85D04">25 m</text>
                        <text x="190" y="88" text-anchor="middle" font-size="12" font-weight="800" fill="#2B1E16">Clôture = Périmètre</text>
                        <text x="190" y="152" text-anchor="middle" font-size="11.5" font-weight="700" fill="#6E5849">Faire le tour complet du rectangle</text>
                    </svg>`
            };

            return svgs[id] || null;
        }

        /* =====================================================================
           DONNÉES PÉDAGOGIQUES COMPLÈTES (10 CHAPITRES MATHS + 9 GRAMMAIRE)
           ===================================================================== */
        const APP_DATA = {
            maths: {
                label: "Mathématiques",
                subtitle: "10 chapitres essentiels de 3ème • Fiches de leçons, schémas SVG & quiz notés sur 20",
                chapters: [
                    {
                        id: "pythagore",
                        featured: true,
                        title: "Théorème de Pythagore",
                        desc: "Hypoténuse, côté de l'angle droit, réciproque et contraposée.",
                        lesson: {
                            points: [
                                "Dans un triangle rectangle, le carré de l'hypoténuse (côté opposé à l'angle droit) est égal à la somme des carrés des deux autres côtés : hypoténuse² = côté₁² + côté₂².",
                                "Pour calculer un côté de l'angle droit, on soustrait le carré de l'autre côté droit au carré de l'hypoténuse.",
                                "Réciproque : si le carré du plus grand côté est égal à la somme des carrés des deux autres côtés, le triangle est rectangle."
                            ],
                            diagram: "pythagore_ref",
                            example: "Dans ABC rectangle en A avec AB = 6 cm et AC = 8 cm : on calcule BC² = 6² + 8² = 36 + 64 = 100. Comme BC > 0, BC = √100 = 10 cm.",
                            tip: "Commence toujours par repérer l'angle droit : le côté en face est l'hypoténuse (le plus long côté). Ne fais pas d'addition quand tu cherches un petit côté !"
                        },
                        questions: [
                            {
                                q: "Dans le triangle ABC rectangle en A ci-dessous, AB = 8 cm et AC = 6 cm. Quelle est la longueur de l'hypoténuse [BC] ?",
                                diagram: "pythagore_q1",
                                options: ["10 cm", "14 cm", "100 cm", "7 cm"],
                                correct: 0,
                                explanation: "D'après le théorème de Pythagore : BC² = AB² + AC² = 8² + 6² = 64 + 36 = 100. Donc BC = √100 = 10 cm."
                            },
                            {
                                q: "Dans le triangle DEF rectangle en D, l'hypoténuse mesure EF = 13 cm et DE = 12 cm. Quelle est la longueur [DF] ?",
                                diagram: "pythagore_q2",
                                options: ["5 cm", "25 cm", "1 cm", "17,7 cm"],
                                correct: 0,
                                explanation: "[DF] est un côté de l'angle droit : DF² = EF² - DE² = 13² - 12² = 169 - 144 = 25. Donc DF = √25 = 5 cm."
                            },
                            {
                                q: "Dans un triangle RST, on a RT = 3 cm, RS = 4 cm et ST = 5 cm. Que peut-on affirmer ?",
                                diagram: "pythagore_q3",
                                options: [
                                    "RST est rectangle en R d'après la réciproque de Pythagore",
                                    "RST n'est pas rectangle",
                                    "RST est rectangle en T",
                                    "On ne peut pas conclure sans angle connu"
                                ],
                                correct: 0,
                                explanation: "Le plus grand côté est [ST] : ST² = 5² = 25. Or RT² + RS² = 3² + 4² = 9 + 16 = 25. Comme ST² = RT² + RS², le triangle est rectangle en R."
                            },
                            {
                                q: "On considère un triangle MNP avec MP = 5 cm, NP = 7 cm et MN = 9 cm. Est-il rectangle ?",
                                diagram: "pythagore_q4",
                                options: [
                                    "Non, car MN² = 81 est différent de MP² + NP² = 74",
                                    "Oui, il est rectangle en P",
                                    "Oui, il est rectangle en M",
                                    "Oui, il est isocèle rectangle"
                                ],
                                correct: 0,
                                explanation: "Le plus grand côté mesure 9 cm : 9² = 81. D'autre part, 5² + 7² = 25 + 49 = 74. Comme 81 ≠ 74, le triangle n'est pas rectangle (contraposée)."
                            },
                            {
                                q: "Une échelle de 2,5 m est posée contre un mur perpendiculaire au sol, son pied étant à 1,5 m du mur. Quelle est la hauteur h atteinte sur le mur ?",
                                diagram: "pythagore_q5",
                                options: ["2 m", "4 m", "1 m", "2,9 m"],
                                correct: 0,
                                explanation: "L'échelle (2,5 m) est l'hypoténuse du triangle rectangle : h² = 2,5² - 1,5² = 6,25 - 2,25 = 4. Ainsi h = √4 = 2 m."
                            }
                        ]
                    },
                    {
                        id: "thales",
                        title: "Théorème de Thalès",
                        desc: "Rapports de longueurs, droites parallèles, réciproque et agrandissement.",
                        lesson: {
                            points: [
                                "Si deux droites sécantes en un point sont coupées par deux droites parallèles, les longueurs des segments correspondants sont proportionnelles.",
                                "Pour la réciproque : il faut vérifier l'égalité des rapports ET l'alignement des points dans le même ordre.",
                                "Lors d'un agrandissement ou d'une réduction de rapport k : longueurs × k, aires × k² et volumes × k³."
                            ],
                            diagram: "thales_ref",
                            example: "Avec (MN) // (BC), AM = 3 cm, AB = 9 cm et AN = 4 cm : AM/AB = AN/AC donne 3/9 = 4/AC, soit AC = (9 × 4) / 3 = 12 cm.",
                            tip: "Vérifie toujours que les numérateurs appartiennent au même petit triangle et les dénominateurs au même grand triangle !"
                        },
                        questions: [
                            {
                                q: "Dans le triangle ABC, (MN) // (BC), AM = 3 cm, AB = 9 cm et AN = 4 cm. Quelle est la longueur AC ?",
                                diagram: "thales_q1",
                                options: ["12 cm", "6,75 cm", "1,33 cm", "16 cm"],
                                correct: 0,
                                explanation: "D'après le théorème de Thalès : AM / AB = AN / AC, soit 3 / 9 = 4 / AC. Donc AC = (9 × 4) / 3 = 36 / 3 = 12 cm."
                            },
                            {
                                q: "Pour prouver que (MN) et (BC) sont parallèles avec la réciproque de Thalès, quelle condition s'ajoute à AM/AB = AN/AC ?",
                                diagram: "thales_q2",
                                options: [
                                    "Les points A, M, B et A, N, C sont alignés dans le même ordre",
                                    "Le triangle ABC a un angle droit",
                                    "Les segments [MN] et [BC] sont égaux",
                                    "Les droites (AB) et (AC) sont perpendiculaires"
                                ],
                                correct: 0,
                                explanation: "La réciproque exige à la fois l'égalité des rapports et l'alignement des points dans le même ordre sur chaque sécante."
                            },
                            {
                                q: "Dans cette configuration sécante en O, on a OA/OB = 0,4 et OC/OD = 0,45. Que peut-on conclure ?",
                                diagram: "thales_q3",
                                options: [
                                    "Les droites (AC) et (BD) ne sont pas parallèles",
                                    "Les droites (AC) et (BD) sont parallèles",
                                    "OA = OC",
                                    "On ne peut rien conclure"
                                ],
                                correct: 0,
                                explanation: "Comme 0,4 ≠ 0,45, l'égalité de Thalès n'est pas vérifiée : les droites (AC) et (BD) ne sont pas parallèles."
                            },
                            {
                                q: "Un côté de 5 cm subit un agrandissement de rapport k = 3. Quelle devient sa longueur ?",
                                diagram: "thales_q4",
                                options: ["15 cm", "8 cm", "45 cm", "1,67 cm"],
                                correct: 0,
                                explanation: "Un agrandissement de rapport k = 3 multiplie toutes les longueurs par 3 : 5 × 3 = 15 cm."
                            },
                            {
                                q: "Si toutes les longueurs d'une figure sont multipliées par 2, par combien son aire est-elle multipliée ?",
                                diagram: "thales_q5",
                                options: ["Par 4", "Par 2", "Par 8", "Par 6"],
                                correct: 0,
                                explanation: "Les aires sont multipliées par k². Ici k = 2, donc l'aire est multipliée par 2² = 4."
                            }
                        ]
                    },
                    {
                        id: "trigonometrie",
                        title: "Trigonométrie",
                        desc: "Cosinus, sinus et tangente pour calculer un angle ou une longueur.",
                        lesson: {
                            points: [
                                "Dans un triangle rectangle, pour un angle aigu α : cos(α) = Adjacent / Hypoténuse, sin(α) = Opposé / Hypoténuse, tan(α) = Opposé / Adjacent.",
                                "Pour calculer un angle, on utilise les touches arccos (cos⁻¹), arcsin (sin⁻¹) ou arctan (tan⁻¹) de la calculatrice réglée en degrés.",
                                "Pour tout angle aigu x : cos²(x) + sin²(x) = 1 et tan(x) = sin(x) / cos(x)."
                            ],
                            diagram: "trigo_ref",
                            example: "Si le côté adjacent à α mesure 5 cm et l'hypoténuse 10 cm : cos(α) = 5 / 10 = 0,5, donc α = arccos(0,5) = 60°.",
                            tip: "Avant une épreuve de Brevet, vérifie toujours que ta calculatrice est en mode DEGRÉS (DEG) et jamais en radians !"
                        },
                        questions: [
                            {
                                q: "Quel repère permet de retrouver rapidement les formules du cosinus, du sinus et de la tangente ?",
                                diagram: "trigo_q1",
                                options: ["CAH • SOH • TOA", "COH • SAH • TAO", "SAC • TOH • HOA", "HCA • HSA • OTA"],
                                correct: 0,
                                explanation: "Cosinus = Adjacent / Hypoténuse (CAH), Sinus = Opposé / Hypoténuse (SOH), Tangente = Opposé / Adjacent (TOA)."
                            },
                            {
                                q: "Dans le triangle ABC rectangle en A ci-dessous, à quoi est égal sin(ABC) ?",
                                diagram: "trigo_q2",
                                options: ["AC / BC", "AB / BC", "AC / AB", "AB / AC"],
                                correct: 0,
                                explanation: "Par rapport à l'angle en B, le côté opposé est [AC] et l'hypoténuse est [BC]. Donc sin(ABC) = AC / BC."
                            },
                            {
                                q: "Dans ce triangle rectangle, le côté adjacent à α mesure 5 cm et l'hypoténuse mesure 10 cm. Quelle est la mesure de α ?",
                                diagram: "trigo_q3",
                                options: ["60°", "30°", "45°", "120°"],
                                correct: 0,
                                explanation: "cos(α) = Adjacent / Hypoténuse = 5 / 10 = 0,5. Or cos(60°) = 0,5, donc α = 60°."
                            },
                            {
                                q: "Quelle relation est toujours vraie pour tout angle aigu x dans un triangle rectangle ?",
                                diagram: "trigo_q4",
                                options: ["cos²(x) + sin²(x) = 1", "cos(x) + sin(x) = 1", "sin(x) = cos(x) + 1", "tan(x) = cos(x) / sin(x)"],
                                correct: 0,
                                explanation: "L'identité trigonométrique fondamentale au collège est cos²(x) + sin²(x) = 1."
                            },
                            {
                                q: "Dans ce triangle rectangle, le côté opposé à un angle de 45° mesure 7 cm. Combien mesure le côté adjacent ?",
                                diagram: "trigo_q5",
                                options: ["7 cm", "14 cm", "3,5 cm", "0,7 cm"],
                                correct: 0,
                                explanation: "Comme tan(45°) = 1 et tan(45°) = Opposé / Adjacent, on a 7 / Adjacent = 1, donc Adjacent = 7 cm."
                            }
                        ]
                    },
                    {
                        id: "calcul_equations",
                        title: "Calcul littéral & équations",
                        desc: "Identités remarquables, factorisation, équations produit nul et inéquations.",
                        lesson: {
                            points: [
                                "Identités remarquables : (a + b)² = a² + 2ab + b², (a - b)² = a² - 2ab + b², (a + b)(a - b) = a² - b².",
                                "Équation produit nul : A × B = 0 équivaut à A = 0 ou B = 0.",
                                "Inéquations : diviser ou multiplier par un nombre négatif inverse le sens de l'inégalité (< devient >)."
                            ],
                            example: "Factoriser 9x² - 16 : on reconnaît (3x)² - 4² = (3x - 4)(3x + 4). Résoudre (3x - 4)(3x + 4) = 0 donne x = 4/3 ou x = -4/3.",
                            tip: "Dans (2x + 3)², pense bien au double produit 2 × 2x × 3 = 12x : le résultat est 4x² + 12x + 9."
                        },
                        questions: [
                            {
                                q: "Quelle est la forme développée et réduite de (2x + 3)² ?",
                                options: ["4x² + 12x + 9", "4x² + 9", "2x² + 12x + 9", "4x² + 6x + 9"],
                                correct: 0,
                                explanation: "Avec (a + b)² = a² + 2ab + b² : (2x)² + 2(2x)(3) + 3² = 4x² + 12x + 9."
                            },
                            {
                                q: "Factorise l'expression 9x² - 16.",
                                options: ["(3x - 4)(3x + 4)", "(9x - 4)(9x + 4)", "(3x - 4)²", "3(3x² - 16)"],
                                correct: 0,
                                explanation: "9x² - 16 = (3x)² - 4². En appliquant a² - b² = (a - b)(a + b), on obtient (3x - 4)(3x + 4)."
                            },
                            {
                                q: "Quelles sont les solutions de l'équation (2x - 6)(x + 4) = 0 ?",
                                options: ["x = 3 ou x = -4", "x = -3 ou x = 4", "x = 6 ou x = -4", "x = 3 uniquement"],
                                correct: 0,
                                explanation: "Un produit est nul si l'un des facteurs est nul : 2x - 6 = 0 ⇒ x = 3, ou x + 4 = 0 ⇒ x = -4."
                            },
                            {
                                q: "Résous l'inéquation : -3x > 12.",
                                options: ["x < -4", "x > -4", "x < 4", "x > 4"],
                                correct: 0,
                                explanation: "On divise par -3 (négatif), donc on inverse le sens de l'inégalité : x < 12 / (-3), soit x < -4."
                            },
                            {
                                q: "Quelles sont les solutions réelles de l'équation x² = 49 ?",
                                options: ["x = 7 ou x = -7", "x = 7 uniquement", "x = 24,5", "Aucune solution"],
                                correct: 0,
                                explanation: "49 > 0, donc x² = 49 admet deux solutions opposées : √49 = 7 et -√49 = -7."
                            }
                        ]
                    },
                    {
                        id: "fonctions",
                        title: "Fonctions linéaires et affines",
                        desc: "Images, antécédents, coefficient directeur, ordonnée à l'origine et pourcentages.",
                        lesson: {
                            points: [
                                "Une fonction affine s'écrit f(x) = ax + b, où a est le coefficient directeur et b l'ordonnée à l'origine.",
                                "Si b = 0, f(x) = ax est une fonction linéaire : sa représentation graphique est une droite passant par l'origine (0 ; 0).",
                                "Augmenter de t% revient à multiplier par (1 + t/100) ; diminuer de t% revient à multiplier par (1 - t/100)."
                            ],
                            example: "Pour f(x) = -2x + 5 : l'image de 3 est f(3) = -2(3) + 5 = -1. L'antécédent de 1 vérifie -2x + 5 = 1, soit x = 2.",
                            tip: "L'image se lit sur l'axe vertical (ordonnées) à partir de x ; l'antécédent se cherche en résolvant f(x) = valeur donnée."
                        },
                        questions: [
                            {
                                q: "Soit f(x) = -2x + 5. Quelle est l'image de 3 par f ?",
                                options: ["-1", "11", "1", "6"],
                                correct: 0,
                                explanation: "On remplace x par 3 : f(3) = -2 × 3 + 5 = -6 + 5 = -1."
                            },
                            {
                                q: "Soit g(x) = 4x - 3. Quel est l'antécédent de 9 par g ?",
                                options: ["3", "33", "1,5", "-3"],
                                correct: 0,
                                explanation: "On résout 4x - 3 = 9 ⇒ 4x = 12 ⇒ x = 3."
                            },
                            {
                                q: "Quelle est la représentation graphique d'une fonction linéaire f(x) = ax ?",
                                options: [
                                    "Une droite passant par l'origine du repère",
                                    "Une droite parallèle à l'axe des abscisses",
                                    "Une courbe qui ne passe jamais par (0 ; 0)",
                                    "Une droite verticale"
                                ],
                                correct: 0,
                                explanation: "Comme f(0) = a × 0 = 0, la droite représentant une fonction linéaire passe toujours par l'origine O(0 ; 0)."
                            },
                            {
                                q: "Un prix diminue de 20 %. Par quel coefficient multiplicateur est-il multiplié ?",
                                options: ["0,8", "0,2", "1,2", "-0,2"],
                                correct: 0,
                                explanation: "Une baisse de 20 % correspond au coefficient 1 - 20/100 = 1 - 0,2 = 0,8."
                            },
                            {
                                q: "Dans l'expression f(x) = 3x - 7, que représente -7 ?",
                                options: [
                                    "L'ordonnée à l'origine",
                                    "Le coefficient directeur",
                                    "L'antécédent de 3",
                                    "La valeur de x"
                                ],
                                correct: 0,
                                explanation: "Dans f(x) = ax + b, le nombre b = -7 est l'ordonnée à l'origine."
                            }
                        ]
                    },
                    {
                        id: "stats_proba",
                        title: "Statistiques & probabilités",
                        desc: "Moyenne, médiane, étendue, équiprobabilité et événements contraires.",
                        lesson: {
                            points: [
                                "La médiane partage une série ordonnée en deux groupes contenant au moins autant de valeurs l'un que l'autre.",
                                "L'étendue mesure la dispersion : Étendue = Valeur maximale - Valeur minimale.",
                                "La probabilité d'un événement est comprise entre 0 et 1 ; la somme des probabilités d'un événement et de son contraire vaut 1."
                            ],
                            example: "Série ordonnée : 11 ; 12 ; 14 ; 15 ; 18 → la médiane est 14 (3ème valeur sur 5) et l'étendue vaut 18 - 11 = 7.",
                            tip: "Range toujours les valeurs dans l'ordre croissant avant de déterminer la médiane !"
                        },
                        questions: [
                            {
                                q: "Voici une série de notes : 12 ; 15 ; 18 ; 11 ; 14. Quelle est la médiane ?",
                                options: ["14", "18", "14,5", "12"],
                                correct: 0,
                                explanation: "Une fois triée dans l'ordre croissant (11 ; 12 ; 14 ; 15 ; 18), la valeur centrale des 5 notes est 14."
                            },
                            {
                                q: "Dans la série ordonnée 8 ; 10 ; 12 ; 16 ; 17 ; 20, quelle est l'étendue ?",
                                options: ["12", "14", "13,8", "20"],
                                correct: 0,
                                explanation: "L'étendue est la différence entre le maximum et le minimum : 20 - 8 = 12."
                            },
                            {
                                q: "Un sac contient 3 jetons verts, 5 jetons rouges et 2 jetons bleus. Quelle est la probabilité de tirer un jeton vert ?",
                                options: ["0,3", "0,5", "3", "0,2"],
                                correct: 0,
                                explanation: "Il y a 10 jetons au total. La probabilité de tirer un jeton vert est 3 / 10 = 0,3."
                            },
                            {
                                q: "Si la probabilité d'un événement A est 0,35, quelle est celle de son événement contraire ?",
                                options: ["0,65", "0,35", "1,35", "0,75"],
                                correct: 0,
                                explanation: "P(contraire de A) = 1 - P(A) = 1 - 0,35 = 0,65."
                            },
                            {
                                q: "On lance deux fois de suite une pièce équilibrée. Quelle est la probabilité d'obtenir deux fois Pile ?",
                                options: ["1/4", "1/2", "1/3", "3/4"],
                                correct: 0,
                                explanation: "Les 4 issues équiprobables sont (P,P), (P,F), (F,P) et (F,F). Une seule issue convient : 1/2 × 1/2 = 1/4."
                            }
                        ]
                    },
                    {
                        id: "arithmetique",
                        title: "Arithmétique & nombres premiers",
                        desc: "Nombres premiers, décomposition en facteurs premiers, fractions et puissances.",
                        lesson: {
                            points: [
                                "Un nombre premier possède exactement deux diviseurs positifs distincts : 1 et lui-même (2, 3, 5, 7, 11, 13, 17, 19...).",
                                "Tout entier supérieur ou égal à 2 peut se décomposer de façon unique en produit de facteurs premiers.",
                                "Règles de puissances : 10ᵃ × 10ᵇ = 10ᵃ⁺ᵇ, 10ᵃ / 10ᵇ = 10ᵃ⁻ᵇ et (10ᵃ)ᵇ = 10ᵃᵇ."
                            ],
                            example: "60 = 2² × 3 × 5. Pour simplifier 84 / 126, on décompose : 84 = 2² × 3 × 7 et 126 = 2 × 3² × 7, soit la fraction irréductible 2 / 3.",
                            tip: "1 n'est pas premier (un seul diviseur) et 2 est le seul nombre premier pair."
                        },
                        questions: [
                            {
                                q: "Quelle est la décomposition en produit de facteurs premiers de 60 ?",
                                options: ["2² × 3 × 5", "4 × 3 × 5", "2 × 30", "2³ × 5"],
                                correct: 0,
                                explanation: "60 = 2 × 2 × 3 × 5 = 2² × 3 × 5 ; tous les facteurs 2, 3 et 5 sont des nombres premiers."
                            },
                            {
                                q: "Pourquoi 1 n'est-il pas un nombre premier ?",
                                options: [
                                    "Il n'a qu'un seul diviseur positif",
                                    "Il est impair",
                                    "Il est plus petit que 2",
                                    "Il divise tous les entiers"
                                ],
                                correct: 0,
                                explanation: "Un nombre premier doit avoir exactement deux diviseurs distincts : 1 et lui-même. Or 1 n'en a qu'un."
                            },
                            {
                                q: "Quelle est la forme irréductible de la fraction 84 / 126 ?",
                                options: ["2 / 3", "42 / 63", "14 / 21", "4 / 6"],
                                correct: 0,
                                explanation: "En simplifiant par le PGCD qui vaut 42 (2 × 3 × 7), on obtient 84 / 126 = 2 / 3."
                            },
                            {
                                q: "Quelle est l'écriture scientifique de 0,000 45 ?",
                                options: ["4,5 × 10⁻⁴", "45 × 10⁻⁵", "4,5 × 10⁴", "0,45 × 10⁻³"],
                                correct: 0,
                                explanation: "L'écriture scientifique s'écrit a × 10ⁿ avec 1 ≤ a < 10 : ici 4,5 × 10⁻⁴."
                            },
                            {
                                q: "Combien vaut (10³)² × 10⁻⁴ ?",
                                options: ["10²", "10¹", "10¹⁰", "10⁻²⁴"],
                                correct: 0,
                                explanation: "(10³)² = 10⁶, puis 10⁶ × 10⁻⁴ = 10⁶⁻⁴ = 10² (soit 100)."
                            }
                        ]
                    },
                    {
                        id: "espace",
                        title: "Géométrie dans l'espace & sections",
                        desc: "Volumes des solides (boule, cône, pyramide, cylindre) et sections planes.",
                        lesson: {
                            points: [
                                "Volume d'une boule de rayon R : V = (4/3) × π × R³. Volume d'une pyramide ou d'un cône : V = (1/3) × Aire de la base × hauteur.",
                                "La section d'une sphère par un plan est un cercle (ou un point si le plan est tangent).",
                                "La section d'un cylindre parallèlement à son axe est un rectangle ; perpendiculairement à son axe, c'est un disque."
                            ],
                            diagram: "espace_ref",
                            example: "Pour une boule de rayon R = 3 cm : V = (4/3) × π × 3³ = (4/3) × π × 27 = 36π cm³ ≈ 113,1 cm³.",
                            tip: "Retiens l'équivalence clé : 1 dm³ = 1 litre (et 1 m³ = 1 000 litres)."
                        },
                        questions: [
                            {
                                q: "Quelle est la formule donnant le volume de cette boule de rayon R ?",
                                diagram: "espace_q1",
                                options: ["(4/3) × π × R³", "4 × π × R²", "π × R² × h", "(1/3) × π × R²"],
                                correct: 0,
                                explanation: "Le volume d'une boule est V = (4/3) × π × R³. (4 × π × R² est l'aire de la sphère.)"
                            },
                            {
                                q: "Quelle est la nature géométrique de la section de cette sphère par un plan ?",
                                diagram: "espace_q2",
                                options: ["Un cercle", "Un carré", "Un rectangle", "Un triangle"],
                                correct: 0,
                                explanation: "Couper une sphère par un plan donne toujours un cercle (ou un point unique dans le cas tangent)."
                            },
                            {
                                q: "Quelle figure obtient-on en coupant ce cylindre parallèlement à son axe ?",
                                diagram: "espace_q3",
                                options: ["Un rectangle", "Un disque", "Un triangle", "Un losange"],
                                correct: 0,
                                explanation: "Une section parallèle à l'axe d'un cylindre de révolution est un rectangle."
                            },
                            {
                                q: "Quelle est la formule du volume d'un cône ou d'une pyramide de hauteur h ?",
                                diagram: "espace_q4",
                                options: [
                                    "(Aire de la base × h) / 3",
                                    "Aire de la base × h",
                                    "(Aire de la base × h) / 2",
                                    "(4/3) × Aire de la base × h"
                                ],
                                correct: 0,
                                explanation: "Le volume d'une pyramide ou d'un cône vaut toujours le tiers du produit de l'aire de la base par la hauteur."
                            },
                            {
                                q: "Quelle contenance en litres correspond à ce cube de 1 dm d'arête (volume 1 dm³) ?",
                                diagram: "espace_q5",
                                options: ["1 litre", "10 litres", "100 litres", "0,1 litre"],
                                correct: 0,
                                explanation: "Par définition, 1 litre correspond exactement à 1 dm³."
                            }
                        ]
                    },
                    {
                        id: "transformations",
                        title: "Transformations & homothéties",
                        desc: "Homothéties (centre et rapport k), rotations, symétries et propriétés conservées.",
                        lesson: {
                            points: [
                                "Une homothétie de centre O et de rapport k ≠ 0 aligne chaque point M, le centre O et l'image M', avec OM' = |k| × OM.",
                                "Si k > 0, l'image est du même côté de O ; si k < 0, elle est de l'autre côté de O (sens inversé).",
                                "Les homothéties, rotations, symétries et translations conservent les angles, l'alignement et le parallélisme."
                            ],
                            diagram: "transfo_ref",
                            example: "Pour une homothétie de centre O et de rapport k = 2,5 : si OA = 4 cm, alors OA' = 2,5 × 4 = 10 cm.",
                            tip: "Si |k| > 1, c'est un agrandissement ; si 0 < |k| < 1, c'est une réduction."
                        },
                        questions: [
                            {
                                q: "La figure F' est l'image de F par une homothétie de centre O. D'après le schéma, que vérifie le rapport k ?",
                                diagram: "transfo_q1",
                                options: [
                                    "k < -1 (négatif et agrandissement)",
                                    "0 < k < 1 (positif et réduction)",
                                    "k > 1 (positif et agrandissement)",
                                    "-1 < k < 0 (négatif et réduction)"
                                ],
                                correct: 0,
                                explanation: "F' est de l'autre côté de O et inversée (k < 0), et plus grande que F (|k| > 1), donc k < -1."
                            },
                            {
                                q: "A' est l'image de A par l'homothétie de centre O et de rapport k = 2,5. Si OA = 4 cm, combien mesure OA' ?",
                                diagram: "transfo_q2",
                                options: ["10 cm", "6,5 cm", "1,6 cm", "8 cm"],
                                correct: 0,
                                explanation: "Comme k = 2,5 > 0, OA' = 2,5 × OA = 2,5 × 4 = 10 cm."
                            },
                            {
                                q: "A' est l'image de A par la rotation de centre O et d'angle 90°. Quelle propriété est vraie ?",
                                diagram: "transfo_q3",
                                options: [
                                    "OA = OA' et l'angle AOA' mesure 90°",
                                    "O est le milieu de [AA']",
                                    "OA' = 2 × OA",
                                    "(OA) et (OA') sont parallèles"
                                ],
                                correct: 0,
                                explanation: "Une rotation conserve les distances au centre (OA = OA') et fait tourner d'un angle de 90°."
                            },
                            {
                                q: "À quelle rotation correspond une symétrie centrale de centre O ?",
                                diagram: "transfo_q4",
                                options: ["Une rotation de centre O et d'angle 180°", "Une rotation d'angle 90°", "Une rotation d'angle 360°", "Une translation"],
                                correct: 0,
                                explanation: "Un demi-tour autour du centre O correspond exactement à une rotation d'angle 180°."
                            },
                            {
                                q: "Quelle grandeur est toujours conservée par une homothétie de rapport k = 2 ?",
                                diagram: "transfo_q5",
                                options: ["La mesure des angles", "Les longueurs", "Les aires", "Les périmètres"],
                                correct: 0,
                                explanation: "L'homothétie multiplie les longueurs par |k| et les aires par k², mais conserve toujours la mesure des angles."
                            }
                        ]
                    },
                    {
                        id: "grandeurs_mesures",
                        title: "Grandeurs & mesures",
                        desc: "Périmètres, aires, conversions d'unités et vitesse / distance / durée.",
                        lesson: {
                            points: [
                                "Vitesse moyenne : v = d / t (avec d en km et t en h pour obtenir v en km/h ; attention aux heures décimales : 1 h 30 min = 1,5 h).",
                                "Conversions d'aires : 1 m² = 100 dm² = 10 000 cm². Conversions de volumes : 1 m³ = 1 000 dm³ = 1 000 L.",
                                "Périmètre d'un cercle de rayon R : P = 2 × π × R. Aire d'un disque : A = π × R²."
                            ],
                            diagram: "grandeurs_ref",
                            example: "Une voiture parcourt 120 km en 1 h 30 min (1,5 h) : sa vitesse moyenne est v = 120 / 1,5 = 80 km/h.",
                            tip: "Pour convertir des minutes en heures, divise le nombre de minutes par 60 (ex. : 15 min = 15/60 h = 0,25 h)."
                        },
                        questions: [
                            {
                                q: "Un cycliste parcourt 90 km en 3 heures. Quelle est sa vitesse moyenne ?",
                                options: ["30 km/h", "270 km/h", "0,033 km/h", "60 km/h"],
                                correct: 0,
                                explanation: "v = distance / temps = 90 / 3 = 30 km/h."
                            },
                            {
                                q: "Combien vaut 1 h 30 min exprimé en heures décimales ?",
                                options: ["1,5 h", "1,3 h", "1,03 h", "90 h"],
                                correct: 0,
                                explanation: "30 minutes correspondent à 30 / 60 = 0,5 heure, soit 1,5 h au total."
                            },
                            {
                                q: "Quelle est l'aire exacte de ce disque de diamètre 10 cm (donc de rayon R = 5 cm) ?",
                                diagram: "grandeurs_q3",
                                options: ["25π cm²", "10π cm²", "100π cm²", "5π cm²"],
                                correct: 0,
                                explanation: "Le rayon vaut R = 5 cm. L'aire du disque est A = π × R² = π × 5² = 25π cm²."
                            },
                            {
                                q: "Combien de centimètres carrés (cm²) y a-t-il dans 2 m² ?",
                                options: ["20 000 cm²", "200 cm²", "2 000 cm²", "200 000 cm²"],
                                correct: 0,
                                explanation: "1 m² = 10 000 cm², donc 2 m² = 2 × 10 000 = 20 000 cm²."
                            },
                            {
                                q: "Quelle longueur de clôture faut-il pour entourer ce rectangle de 40 m de long sur 25 m de large ?",
                                diagram: "grandeurs_q5",
                                options: ["130 m", "1 000 m", "65 m", "90 m"],
                                correct: 0,
                                explanation: "Entourer le terrain correspond au périmètre : 2 × (40 + 25) = 2 × 65 = 130 m."
                            }
                        ]
                    }
                ]
            },
            grammaire: {
                label: "Grammaire",
                subtitle: "9 chapitres complets de 3ème • Fiches de leçons & quiz notés sur 20",
                chapters: [
                    {
                        id: "expansions_nom",
                        title: "Les expansions du nom",
                        desc: "Adjectif épithète, complément du nom et proposition subordonnée relative.",
                        lesson: {
                            points: [
                                "L'expansion du nom enrichit un nom noyau : c'est l'adjectif épithète, le complément du nom ou la proposition subordonnée relative.",
                                "L'adjectif épithète est rattaché directement au nom (liée) ou séparé par une virgule (détachée).",
                                "Le complément du nom est introduit par une préposition (de, à, en, pour, sans...)."
                            ],
                            example: "Dans « la maison en pierre [que nous aimons] » : « en pierre » est complément du nom et « que nous aimons » est subordonnée relative.",
                            tip: "Ne confonds pas l'adjectif épithète (lié au nom) et l'attribut du sujet (séparé du sujet par un verbe d'état comme être, sembler, paraître)."
                        },
                        questions: [
                            {
                                q: "Dans « Le vieux château en ruine domine la vallée », quelle est la fonction de « en ruine » ?",
                                options: ["Complément du nom château", "Adjectif épithète", "Attribut du sujet", "Complément circonstanciel"],
                                correct: 0,
                                explanation: "« En ruine » est un groupe prépositionnel rattaché au nom « château » : c'est un complément du nom."
                            },
                            {
                                q: "Dans « Inquiet, Elliot relut sa copie », quelle est la fonction de « Inquiet » ?",
                                options: ["Adjectif épithète détachée", "Attribut du sujet", "Sujet", "Complément du nom"],
                                correct: 0,
                                explanation: "« Inquiet » qualifie « Elliot » et est détaché par une virgule : c'est une épithète détachée."
                            },
                            {
                                q: "Parmi ces groupes, lequel n'est PAS une expansion du nom ?",
                                options: [
                                    "L'attribut du sujet après un verbe d'état",
                                    "L'adjectif épithète",
                                    "Le complément du nom",
                                    "La subordonnée relative"
                                ],
                                correct: 0,
                                explanation: "L'attribut du sujet dépend du sujet par un verbe d'état, tandis que l'expansion du nom enrichit un nom."
                            },
                            {
                                q: "Dans « Un livre passionnant attend sur la table », quelle est la fonction de « passionnant » ?",
                                options: ["Épithète liée au nom livre", "Attribut du sujet", "COD", "COI"],
                                correct: 0,
                                explanation: "« Passionnant » est placé directement à côté du nom « livre » sans virgule : c'est une épithète liée."
                            },
                            {
                                q: "Dans « La route de la montagne était enneigée », quel est le noyau du groupe nominal sujet ?",
                                options: ["route", "montagne", "enneigée", "La"],
                                correct: 0,
                                explanation: "Le nom noyau est « route » ; « de la montagne » est un complément du nom qui le précise."
                            }
                        ]
                    },
                    {
                        id: "subordonnees_relatives",
                        title: "Les propositions subordonnées relatives",
                        desc: "Antécédent et pronoms relatifs (qui, que, quoi, dont, où, lequel).",
                        lesson: {
                            points: [
                                "La proposition subordonnée relative complète un nom ou un pronom appelé antécédent.",
                                "Elle est introduite par un pronom relatif : qui (souvent sujet), que (souvent COD), dont (complément introduit par « de »), où (lieu ou temps).",
                                "Elle occupe la fonction d'expansion du nom (complément de l'antécédent)."
                            ],
                            example: "« Le roman dont je te parle » : « dont » remplace « duquel / de ce roman » et « dont je te parle » est relative, complément de l'antécédent « roman ».",
                            tip: "Si tu peux remplacer le pronom relatif par « duquel / de laquelle », pense à « dont » !"
                        },
                        questions: [
                            {
                                q: "Dans « Le film que nous avons vu hier était captivant », quel est l'antécédent de « que » ?",
                                options: ["Le film", "hier", "nous", "captivant"],
                                correct: 0,
                                explanation: "Le pronom relatif « que » représente le nom placé juste avant lui : « Le film »."
                            },
                            {
                                q: "Complète : « Voici la ville ... j'ai passé mon enfance. »",
                                options: ["où", "dont", "qui", "quoi"],
                                correct: 0,
                                explanation: "Le pronom relatif « où » exprime ici le lieu (la ville dans laquelle)."
                            },
                            {
                                q: "Dans « L'élève dont le projet a été retenu est ravi », quelle fonction occupe « dont » ?",
                                options: ["Complément du nom projet", "Sujet", "COD", "Complément circonstanciel de lieu"],
                                correct: 0,
                                explanation: "« Dont » équivaut à « duquel » dans « le projet de cet élève » : il est complément du nom « projet »."
                            },
                            {
                                q: "Quelle est la fonction grammaticale de la subordonnée relative dans « Les amis qui m'accompagnent arrivent » ?",
                                options: ["Expansion du nom amis", "COD du verbe arrivent", "Attribut du sujet", "Complément circonstanciel"],
                                correct: 0,
                                explanation: "Une proposition subordonnée relative a toujours la fonction d'expansion du nom (complément de son antécédent)."
                            },
                            {
                                q: "Dans « Qui vivra verra », y a-t-il un antécédent exprimé devant « Qui » ?",
                                options: ["Non, c'est une relative sans antécédent", "Oui, « verra »", "Oui, c'est un nom propre", "Oui, c'est un adverbe"],
                                correct: 0,
                                explanation: "Dans un proverbe comme « Qui vivra verra », « Qui » a un sens indéfini (« Celui qui ») sans antécédent nominal explicite."
                            }
                        ]
                    },
                    {
                        id: "subordonnees_conjonctives",
                        title: "Subordonnées conjonctives & circonstancielles",
                        desc: "Complétives par « que » et circonstancielles (cause, but, conséquence, temps, concession).",
                        lesson: {
                            points: [
                                "La subordonnée conjonctive complétive est souvent introduite par « que » et complète un verbe (souvent COD).",
                                "La subordonnée circonstancielle indique les circonstances de l'action : temps, cause, conséquence, but, condition ou concession.",
                                "Attention à la nuance : « parce que » exprime la cause, « si bien que » ou « tellement... que » exprime la conséquence, « afin que » exprime le but."
                            ],
                            example: "« Il révise afin qu'il réussisse. » → « afin que » (+ subjonctif) introduit une circonstancielle de but.",
                            tip: "Vérifie le mode après la conjonction : « afin que / bien que » demandent le subjonctif, tandis que « parce que / pendant que » utilisent l'indicatif."
                        },
                        questions: [
                            {
                                q: "Dans « Je souhaite que tu réussisses ton brevet », quelle est la nature de « que tu réussisses ton brevet » ?",
                                options: [
                                    "Subordonnée conjonctive complétive",
                                    "Subordonnée relative",
                                    "Proposition indépendante",
                                    "Subordonnée participiale"
                                ],
                                correct: 0,
                                explanation: "Introduite par la conjonction « que » et COD du verbe « souhaite », c'est une subordonnée conjonctive complétive."
                            },
                            {
                                q: "Quelle circonstance exprime « Comme il pleuvait, nous sommes restés à la maison » ?",
                                options: ["La cause", "Le but", "La conséquence", "La condition"],
                                correct: 0,
                                explanation: "En tête de phrase, « Comme » introduit fréquemment une subordonnée circonstancielle de cause."
                            },
                            {
                                q: "Quelle circonstance exprime « Il a tant couru qu'il en a perdu le souffle » ?",
                                options: ["La conséquence", "La cause", "Le but", "L'opposition"],
                                correct: 0,
                                explanation: "La corrélation « tant ... que » exprime le résultat ou la conséquence de l'action."
                            },
                            {
                                q: "Quelle nuance exprime « Bien qu'il fasse froid, il sort sans manteau » ?",
                                options: ["La concession", "La cause", "La conséquence", "Le temps"],
                                correct: 0,
                                explanation: "« Bien que » (+ subjonctif) introduit une concession (un obstacle qui n'empêche pas l'action principale)."
                            },
                            {
                                q: "Quelle conjonction introduit une circonstancielle de but ?",
                                options: ["afin que", "parce que", "lorsque", "puisque"],
                                correct: 0,
                                explanation: "« Afin que » (ou « pour que ») introduit un but visé."
                            }
                        ]
                    },
                    {
                        id: "temps_indicatif",
                        title: "Les valeurs des temps de l'indicatif",
                        desc: "Présent (énonciation, vérité générale, narration), imparfait et passé simple.",
                        lesson: {
                            points: [
                                "Au présent de l'indicatif : présent d'énonciation (au moment où l'on parle), de vérité générale, d'habitude ou de narration (dans un récit au passé).",
                                "Dans un récit au passé, l'imparfait plante le décor (description, habitude, action longue) et le passé simple fait avancer l'action (action brève, achevée).",
                                "Le futur antérieur exprime une action future achevée avant une autre action future."
                            ],
                            example: "« L'eau bout à 100 °C. » → présent de vérité générale. « Soudain, la porte s'ouvrit. » → passé simple d'action soudaine.",
                            tip: "Pour justifier un temps au Brevet, relie toujours sa valeur au contexte précis de la phrase !"
                        },
                        questions: [
                            {
                                q: "Quelle est la valeur du présent dans : « La Terre tourne autour du Soleil » ?",
                                options: ["Présent de vérité générale", "Présent d'énonciation", "Présent de narration", "Présent d'habitude"],
                                correct: 0,
                                explanation: "C'est un fait scientifique permanent et intemporel : c'est un présent de vérité générale."
                            },
                            {
                                q: "Dans un texte écrit au passé, à quoi sert l'emploi soudain du présent dans : « Soudain, il bondit et franchit le mur » ?",
                                options: [
                                    "Présent de narration (rendre la scène plus vivante)",
                                    "Présent de vérité générale",
                                    "Présent d'habitude",
                                    "Futur proche"
                                ],
                                correct: 0,
                                explanation: "Le présent de narration actualise une action passée pour la rendre plus vive et dramatique."
                            },
                            {
                                q: "Quelle est la valeur de l'imparfait dans : « Tous les mercredis, il allait à l'entraînement » ?",
                                options: ["Imparfait d'habitude", "Imparfait de description", "Action brève", "Conditionnel"],
                                correct: 0,
                                explanation: "« Tous les mercredis » indique une répétition régulière dans le passé : c'est un imparfait d'habitude."
                            },
                            {
                                q: "Dans « Il marchait lentement quand un bruit le fit sursauter », quelle est la valeur de « fit » ?",
                                options: [
                                    "Passé simple d'action brève / soudaine",
                                    "Imparfait de description",
                                    "Passé composé",
                                    "Plus-que-parfait"
                                ],
                                correct: 0,
                                explanation: "Le passé simple exprime ici l'action soudaine et brève qui interrompt l'action en cours à l'imparfait."
                            },
                            {
                                q: "Quel temps exprime une action passée antérieure à une autre action passée dans un récit ?",
                                options: ["Le plus-que-parfait", "Le futur simple", "Le présent", "Le conditionnel présent"],
                                correct: 0,
                                explanation: "Le plus-que-parfait marque l'antériorité dans le passé par rapport à l'imparfait ou au passé simple."
                            }
                        ]
                    },
                    {
                        id: "conditionnel_subjonctif",
                        title: "Le conditionnel et le subjonctif",
                        desc: "Hypothèse, futur dans le passé, politesse, souhait, doute et obligation.",
                        lesson: {
                            points: [
                                "Le conditionnel exprime notamment l'hypothèse (« Si + imparfait → conditionnel présent »), le futur dans le passé ou la politesse / atténuation.",
                                "Le subjonctif est le mode du non-réel envisagé : souhait, volonté, doute, émotion ou nécessité (« Il faut que... »).",
                                "Attention à l'orthographe : au conditionnel présent, on retrouve les terminaisons de l'imparfait (-ais, -ais, -ait, -ions, -iez, -aient) après le radical du futur."
                            ],
                            example: "« Je voudrais un renseignement. » → conditionnel de politesse. « Il faut que tu sois attentif. » → subjonctif d'obligation.",
                            tip: "Ne confonds pas « je voudrais » (conditionnel) et « je voulais » (imparfait) : entends-tu le son [r] du futur ?"
                        },
                        questions: [
                            {
                                q: "Quelle est la valeur du conditionnel dans : « Pourriez-vous m'indiquer l'heure, s'il vous plaît ? »",
                                options: ["Politesse / atténuation", "Futur dans le passé", "Regret", "Ordre"],
                                correct: 0,
                                explanation: "Le conditionnel adoucit la demande pour exprimer la politesse."
                            },
                            {
                                q: "Complète : « Si j'avais plus de temps, je ... davantage. »",
                                options: ["lirais", "lirai", "lisais", "lise"],
                                correct: 0,
                                explanation: "Avec « Si + imparfait » (« avais »), on emploie le conditionnel présent : « je lirais »."
                            },
                            {
                                q: "Dans « Il a promis qu'il viendrait le lendemain », quelle valeur a « viendrait » ?",
                                options: ["Futur dans le passé", "Conditionnel de politesse", "Hypothèse irréelle", "Subjonctif"],
                                correct: 0,
                                explanation: "L'action est située dans l'avenir par rapport à un moment passé (« a promis ») : c'est le futur dans le passé."
                            },
                            {
                                q: "Quel mode est employé dans : « Je doute qu'il ait compris la consigne » ?",
                                options: ["Le subjonctif", "L'indicatif", "L'impératif", "L'infinitif"],
                                correct: 0,
                                explanation: "Après l'expression d'un doute (« Je doute que »), on emploie le subjonctif (« ait compris »)."
                            },
                            {
                                q: "Quelle terminaison complète « Nous ... heureux de réussir » au conditionnel présent ?",
                                options: ["-erions", "-ons", "-ions", "-erons"],
                                correct: 0,
                                explanation: "Au conditionnel présent, la 1ère personne du pluriel se termine toujours par -ions (ici « serions »)."
                            }
                        ]
                    },
                    {
                        id: "discours_rapporte",
                        title: "Discours direct, indirect et indirect libre",
                        desc: "Transposition des pronoms, temps, indicateurs de temps et ponctuation.",
                        lesson: {
                            points: [
                                "Discours direct : paroles rapportées mot pour mot, souvent avec guillemets (« ... »), deux-points et tirets.",
                                "Discours indirect : paroles intégrées dans une subordonnée (il déclare que..., il demande si...).",
                                "Discours indirect libre : absence de verbe introducteur et de guillemets, tout en conservant le ton ou des marques expressives des paroles/pensées."
                            ],
                            example: "Direct : Il dit : « Je pars demain. » → Indirect (au passé) : Il a dit qu'il partait le lendemain.",
                            tip: "Au discours indirect, une question fermée s'introduit par « si » sans point d'interrogation final."
                        },
                        questions: [
                            {
                                q: "Transforme au discours indirect : Elle a dit : « Je viendrai demain. »",
                                options: [
                                    "Elle a dit qu'elle viendrait le lendemain.",
                                    "Elle a dit qu'elle viendra demain.",
                                    "Elle a dit qu'elle venait hier.",
                                    "Elle a dit : qu'elle viendrait demain."
                                ],
                                correct: 0,
                                explanation: "Avec un verbe introducteur au passé, « viendrai » (futur) devient « viendrait » (conditionnel) et « demain » devient « le lendemain »."
                            },
                            {
                                q: "Comment rapporte-t-on au discours indirect : Il demande : « As-tu fini ? »",
                                options: [
                                    "Il demande si j'ai fini.",
                                    "Il demande que j'ai fini.",
                                    "Il demande si as-tu fini ?",
                                    "Il demande est-ce que j'ai fini ?"
                                ],
                                correct: 0,
                                explanation: "L'interrogation totale est introduite par « si » et redevient une phrase déclarative sans inversion ni point d'interrogation."
                            },
                            {
                                q: "Qu'est-ce qui caractérise le discours indirect libre ?",
                                options: [
                                    "Absence de verbe introducteur et de guillemets, mais paroles/pensées intégrées au récit",
                                    "Présence obligatoire de guillemets",
                                    "Uniquement des dialogues de théâtre",
                                    "L'emploi exclusif du futur simple"
                                ],
                                correct: 0,
                                explanation: "Le discours indirect libre mêle la voix du personnage au récit sans verbe introducteur ni guillemets."
                            },
                            {
                                q: "Dans la transposition au passé, que devient « hier » au discours indirect ?",
                                options: ["la veille", "le lendemain", "ce jour-là", "aujourd'hui"],
                                correct: 0,
                                explanation: "« Hier » devient « la veille » lorsque le repère temporel est au passé."
                            },
                            {
                                q: "Quelle ponctuation est typique du discours direct dans un dialogue ?",
                                options: [
                                    "Deux-points, guillemets (« ») et tirets (-)",
                                    "Uniquement des points-virgules",
                                    "Des crochets systématiques",
                                    "Aucune ponctuation"
                                ],
                                correct: 0,
                                explanation: "Le discours direct marque nettement la frontière entre le récit et les paroles prononcées."
                            }
                        ]
                    },
                    {
                        id: "figures_style",
                        title: "Les figures de style",
                        desc: "Comparaison, métaphore, personnification, hyperbole, oxymore et anaphore.",
                        lesson: {
                            points: [
                                "Comparaison : rapproche deux éléments à l'aide d'un outil comparatif (comme, tel, pareil à, semblable à...).",
                                "Métaphore : rapproche deux éléments sans outil comparatif.",
                                "Personnification : prête des traits humains à un être inanimé ou un animal ; Hyperbole : exagération ; Oxymore : alliance de deux mots opposés."
                            ],
                            example: "« Il est agile comme un chat » = comparaison ; « C'est un éclair sur le terrain » = métaphore ; « une douce violence » = oxymore.",
                            tip: "Cherche d'abord s'il y a un mot-outil comme « comme » ou « tel » : s'il n'y en a pas, pense à la métaphore !"
                        },
                        questions: [
                            {
                                q: "Quelle figure de style est employée dans : « Cet élève est un puits de science » ?",
                                options: ["Une métaphore", "Une comparaison", "Une anaphore", "Un oxymore"],
                                correct: 0,
                                explanation: "On associe l'élève à un « puits de science » sans outil de comparaison : c'est une métaphore."
                            },
                            {
                                q: "Quelle figure consiste à exagérer fortement une idée (ex. : « Je t'ai attendu mille ans ») ?",
                                options: ["L'hyperbole", "La personnification", "La litote", "L'antithèse"],
                                correct: 0,
                                explanation: "L'hyperbole accentue l'idée par l'exagération."
                            },
                            {
                                q: "Quelle figure associe deux termes de sens opposé dans : « cette obscure clarté » ?",
                                options: ["Un oxymore", "Une comparaison", "Une hyperbole", "Une énumération"],
                                correct: 0,
                                explanation: "« Obscure » et « clarté » sont deux mots contradictoires rapprochés : c'est un oxymore."
                            },
                            {
                                q: "Dans « Le vent chuchotait à travers les branches », quelle figure est utilisée ?",
                                options: ["La personnification", "L'hyperbole", "L'oxymore", "La périphrase"],
                                correct: 0,
                                explanation: "Le verbe « chuchotait » attribue une action humaine au vent : c'est une personnification."
                            },
                            {
                                q: "Comment appelle-t-on la répétition d'un même mot ou groupe de mots en début de phrases ou de vers ?",
                                options: ["Une anaphore", "Une métaphore", "Une comparaison", "Une litote"],
                                correct: 0,
                                explanation: "L'anaphore consiste à répéter un même terme en tête de plusieurs segments successifs."
                            }
                        ]
                    },
                    {
                        id: "fonctions_analyse",
                        title: "Fonctions grammaticales & analyse de la phrase",
                        desc: "Sujet, COD, COI, attribut du sujet, compléments circonstanciels et propositions.",
                        lesson: {
                            points: [
                                "Le COD répond à « qui ? » ou « quoi ? » directement après le verbe ; le COI est introduit par une préposition (à, de...).",
                                "Après un verbe d'état (être, paraître, sembler, devenir, demeurer, rester, avoir l'air), on trouve un attribut du sujet.",
                                "Une phrase simple contient un seul verbe conjugué ; une phrase complexe en contient plusieurs (juxtaposés, coordonnés ou subordonnés)."
                            ],
                            example: "« Les joueurs semblent épuisés. » → « épuisés » est attribut du sujet « Les joueurs » via le verbe d'état « semblent ».",
                            tip: "Pour repérer un complément circonstanciel, teste s'il peut être déplacé ou supprimé."
                        },
                        questions: [
                            {
                                q: "Dans « Les élèves semblent concentrés », quelle est la fonction de « concentrés » ?",
                                options: ["Attribut du sujet", "COD", "Épithète liée", "Complément circonstanciel de lieu"],
                                correct: 0,
                                explanation: "« Semblent » est un verbe d'état : « concentrés » qualifie le sujet « Les élèves » et a la fonction d'attribut du sujet."
                            },
                            {
                                q: "Dans « Elliot révise ses leçons chaque soir », quelle est la fonction de « ses leçons » ?",
                                options: ["COD", "COI", "Sujet", "Attribut du sujet"],
                                correct: 0,
                                explanation: "Elliot révise quoi ? « ses leçons », directement rattaché au verbe sans préposition : c'est un COD."
                            },
                            {
                                q: "Dans « Chaque soir, Elliot révise », quelle est la fonction de « Chaque soir » ?",
                                options: ["Complément circonstanciel de temps", "COD", "Sujet", "COI"],
                                correct: 0,
                                explanation: "« Chaque soir » précise quand se déroule l'action et peut se déplacer : c'est un complément circonstanciel de temps."
                            },
                            {
                                q: "Combien de propositions contient la phrase : « Le soleil brille, les oiseaux chantent. » ?",
                                options: ["2 propositions indépendantes juxtaposées", "1 proposition simple", "3 propositions", "1 principale et 1 relative"],
                                correct: 0,
                                explanation: "Il y a deux verbes conjugués (« brille » et « chantent ») séparés par une virgule : deux propositions indépendantes juxtaposées."
                            },
                            {
                                q: "Dans « Il s'intéresse à l'astronomie », quelle est la fonction de « à l'astronomie » ?",
                                options: ["COI", "COD", "Attribut du sujet", "Épithète"],
                                correct: 0,
                                explanation: "Il s'intéresse à quoi ? « à l'astronomie », introduit par la préposition « à » : c'est un COI."
                            }
                        ]
                    },
                    {
                        id: "participe_passe_ortho",
                        title: "Accord du participe passé & orthographe",
                        desc: "Participe passé avec être, avoir, verbes pronominaux et homophones grammaticaux.",
                        lesson: {
                            points: [
                                "Avec l'auxiliaire ÊTRE (et à la voix passive), le participe passé s'accorde en genre et en nombre avec le sujet.",
                                "Avec l'auxiliaire AVOIR, le participe passé ne s'accorde jamais avec le sujet : il s'accorde uniquement avec le COD si celui-ci est placé AVANT le verbe.",
                                "Homophones à maîtriser : ces (démonstratif) / ses (possessif) ; a / à ; est / et ; on / ont ; ou / où."
                            ],
                            example: "« Les lettres que j'ai écrites sont parties. » → COD « que » (= les lettres, fém. plur.) placé avant « ai écrites » : accord en -es.",
                            tip: "Pose la question « qui ? » ou « quoi ? » après le verbe conjugué pour trouver le COD : s'il est avant, accorde !"
                        },
                        questions: [
                            {
                                q: "Complète : « Les fleurs que j'ai ... sentent bon. »",
                                options: ["cueillies", "cueilli", "cueillis", "cueillie"],
                                correct: 0,
                                explanation: "Auxiliaire « avoir » : le COD « que » (= les fleurs, fém. plur.) est placé avant le verbe, donc on accorde : « cueillies »."
                            },
                            {
                                q: "Complète : « Hier, j'ai ... des fleurs dans le jardin. »",
                                options: ["cueilli", "cueillies", "cueillis", "cueillie"],
                                correct: 0,
                                explanation: "Ici le COD « des fleurs » est placé APRÈS le verbe : avec « avoir », le participe passé reste invariable (« cueilli »)."
                            },
                            {
                                q: "Complète : « Les lettres sont ... ce matin. »",
                                options: ["arrivées", "arrivé", "arrivés", "arrivée"],
                                correct: 0,
                                explanation: "Avec l'auxiliaire « être », le participe passé s'accorde avec le sujet « Les lettres » (féminin pluriel) : « arrivées »."
                            },
                            {
                                q: "Choisis la bonne paire d'homophones : « ... exercices sont clairs et Elliot ... compris. »",
                                options: ["Ces / a", "Ses / à", "C'est / a", "Ces / à"],
                                correct: 0,
                                explanation: "« Ces » est un déterminant démonstratif devant « exercices » ; « a » est l'auxiliaire avoir (remplaçable par « avait »)."
                            },
                            {
                                q: "Complète : « Elles se sont ... dans la cour. »",
                                options: ["retrouvées", "retrouvé", "retrouvés", "retrouvée"],
                                correct: 0,
                                explanation: "Dans « se retrouver » (sens réfléchi), le pronom « se » est COD placé avant le verbe et représente « Elles » (féminin pluriel) : « retrouvées »."
                            }
                        ]
                    }
                ]
            }
        };

        /* =====================================================================
           ÉTAT DE L'APPLICATION & NAVIGATION
           ===================================================================== */
        const state = {
            view: 'home', // 'home' | 'chapters' | 'lesson' | 'quiz' | 'results'
            subject: null, // 'maths' | 'grammaire'
            chapterIdx: 0,
            questionIdx: 0,
            answers: [],
            answered: false,
            lastWasWrong: false
        };

        const mainView = document.getElementById('main-view');
        const breadcrumb = document.getElementById('breadcrumb');
        const btnHome = document.getElementById('btn-home');
        const lessonModal = document.getElementById('lesson-modal');

        function goHome() {
            closeLessonModal();
            state.view = 'home';
            state.subject = null;
            state.chapterIdx = 0;
            state.questionIdx = 0;
            state.answers = [];
            state.answered = false;
            state.lastWasWrong = false;
            render();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function openSubject(subjectKey) {
            closeLessonModal();
            state.view = 'chapters';
            state.subject = subjectKey;
            state.answered = false;
            state.lastWasWrong = false;
            render();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function openLessonScreen(chapterIdx) {
            closeLessonModal();
            state.view = 'lesson';
            state.chapterIdx = chapterIdx;
            render();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function startQuizScreen(chapterIdx) {
            closeLessonModal();
            state.view = 'quiz';
            state.chapterIdx = chapterIdx;
            state.questionIdx = 0;
            state.answers = [];
            state.answered = false;
            state.lastWasWrong = false;
            render();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function openLessonModal() {
            const chapter = APP_DATA[state.subject].chapters[state.chapterIdx];
            document.getElementById('modal-lesson-title').textContent = chapter.title;
            document.getElementById('modal-lesson-content').innerHTML = renderLessonBlocksHTML(chapter);
            lessonModal.classList.add('is-open');
        }

        function closeLessonModal() {
            lessonModal.classList.remove('is-open');
        }

        function handleBackdropClick(event) {
            if (event.target === lessonModal) {
                closeLessonModal();
            }
        }

        document.addEventListener('keydown', (event) => {
            if (event.key === 'Escape' && lessonModal.classList.contains('is-open')) {
                closeLessonModal();
            }
        });

        function submitAnswer(optionIdx) {
            if (state.answered) return;
            const chapter = APP_DATA[state.subject].chapters[state.chapterIdx];
            const question = chapter.questions[state.questionIdx];

            state.answered = true;
            state.answers[state.questionIdx] = optionIdx;

            if (optionIdx === question.correct) {
                state.lastWasWrong = false;
                triggerConfetti(45);
            } else {
                state.lastWasWrong = true;
            }

            render();
        }

        function goNextQuestion() {
            const chapter = APP_DATA[state.subject].chapters[state.chapterIdx];
            state.lastWasWrong = false;

            if (state.questionIdx + 1 < chapter.questions.length) {
                state.questionIdx += 1;
                state.answered = false;
                render();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            } else {
                state.view = 'results';
                render();
                window.scrollTo({ top: 0, behavior: 'smooth' });

                let goodCount = 0;
                chapter.questions.forEach((q, i) => {
                    if (state.answers[i] === q.correct) goodCount += 1;
                });
                const note20 = (goodCount / chapter.questions.length) * 20;
                if (note20 >= 12) {
                    triggerConfetti(80);
                }
            }
        }

        /* =====================================================================
           RENDU DES ÉCRANS
           ===================================================================== */
        function updateHeader() {
            if (state.view === 'home') {
                btnHome.style.display = 'none';
                breadcrumb.textContent = 'Accueil';
            } else {
                btnHome.style.display = 'inline-flex';
                const subjLabel = APP_DATA[state.subject].label;
                if (state.view === 'chapters') {
                    breadcrumb.textContent = subjLabel;
                } else {
                    const chapTitle = APP_DATA[state.subject].chapters[state.chapterIdx].title;
                    const modeLabel = state.view === 'lesson' ? 'Leçon' : (state.view === 'quiz' ? 'Quiz' : 'Bilan /20');
                    breadcrumb.textContent = `${subjLabel} • ${chapTitle} (${modeLabel})`;
                }
            }
        }

        function render() {
            updateHeader();

            switch (state.view) {
                case 'home':
                    renderHome();
                    break;
                case 'chapters':
                    renderChapters();
                    break;
                case 'lesson':
                    renderLesson();
                    break;
                case 'quiz':
                    renderQuiz();
                    break;
                case 'results':
                    renderResults();
                    break;
            }
        }

        /* --- ÉCRAN 1 : ACCUEIL --- */
        function renderHome() {
            mainView.innerHTML = `
                <section class="anim-enter">
                    <div class="hero-card">
                        <div class="hero-shapes" aria-hidden="true">
                            <svg class="shape-1 float-a" viewBox="0 0 100 100" fill="none" stroke="#FFFFFF" stroke-width="7">
                                <polygon points="50,10 92,84 8,84"/>
                            </svg>
                            <svg class="shape-2 float-b" viewBox="0 0 100 100" fill="#FFFFFF">
                                <circle cx="50" cy="50" r="42"/>
                            </svg>
                            <svg class="shape-3 float-a" viewBox="0 0 100 100" fill="none" stroke="#FFFFFF" stroke-width="7">
                                <rect x="16" y="16" width="68" height="68" rx="14"/>
                            </svg>
                        </div>

                        <div class="hero-content">
                            <div class="hero-badge">
                                <span>Classe de 3ème • Préparation Brevet</span>
                            </div>
                            <h1 class="hero-title">Bonjour Elliot, prêt pour le Brevet ?</h1>
                            <p class="hero-desc">
                                Révise chaque chapitre à ton rythme : commence par une <strong>fiche de leçon claire</strong> avec schéma de référence, puis entraîne-toi avec un <strong>quiz noté sur 20</strong> et ses explications détaillées.
                            </p>
                        </div>
                    </div>

                    <h2 class="section-heading">Choisis ta matière</h2>

                    <div class="subject-grid">
                        <button type="button" class="subject-card anim-stagger" style="animation-delay: 0.06s;" onclick="openSubject('maths')">
                            <div>
                                <div class="subject-icon maths" aria-hidden="true">
                                    <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                                        <rect x="4" y="2" width="16" height="20" rx="2"></rect>
                                        <line x1="8" y1="6" x2="16" y2="6"></line>
                                        <line x1="16" y1="14" x2="16" y2="18"></line>
                                        <path d="M16 10h.01"></path>
                                        <path d="M12 10h.01"></path>
                                        <path d="M8 10h.01"></path>
                                        <path d="M12 14h.01"></path>
                                        <path d="M8 14h.01"></path>
                                        <path d="M12 18h.01"></path>
                                        <path d="M8 18h.01"></path>
                                    </svg>
                                </div>
                                <div class="subject-top-row">
                                    <h3 class="subject-title">Mathématiques</h3>
                                    <span class="chip-count">10 chapitres</span>
                                </div>
                                <p class="subject-desc">
                                    Théorème de Pythagore, Thalès, Trigonométrie, Calcul littéral &amp; équations, Fonctions, Statistiques &amp; probabilités, Arithmétique, Espace, Transformations et Grandeurs &amp; mesures.
                                </p>
                            </div>
                            <span class="subject-cta">
                                <span>Voir les chapitres de Maths</span>
                                <span aria-hidden="true">→</span>
                            </span>
                        </button>

                        <button type="button" class="subject-card grammaire anim-stagger" style="animation-delay: 0.14s;" onclick="openSubject('grammaire')">
                            <div>
                                <div class="subject-icon grammaire" aria-hidden="true">
                                    <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                                        <path d="M12 20h9"></path>
                                        <path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
                                    </svg>
                                </div>
                                <div class="subject-top-row">
                                    <h3 class="subject-title">Grammaire</h3>
                                    <span class="chip-count">9 chapitres</span>
                                </div>
                                <p class="subject-desc">
                                    Expansions du nom, Subordonnées relatives, Conjonctives &amp; circonstancielles, Temps de l'indicatif, Conditionnel &amp; subjonctif, Discours rapporté, Figures de style, Fonctions et Participe passé.
                                </p>
                            </div>
                            <span class="subject-cta">
                                <span>Voir les chapitres de Grammaire</span>
                                <span aria-hidden="true">→</span>
                            </span>
                        </button>
                    </div>
                </section>
            `;
        }

        /* --- ÉCRAN 2 : SÉLECTION DE CHAPITRE --- */
        function renderChapters() {
            const subj = APP_DATA[state.subject];

            const cardsHTML = subj.chapters.map((chap, idx) => {
                const hasGeo = Boolean(chap.lesson.diagram) || chap.questions.some(q => Boolean(q.diagram));
                const featuredClass = chap.featured ? 'featured-pythagore' : '';
                return `
                    <button type="button" class="chapter-card ${featuredClass} anim-stagger" style="animation-delay: ${Math.min(idx * 0.04, 0.36)}s;" onclick="openLessonScreen(${idx})">
                        <div>
                            <div class="chapter-meta">
                                <span class="chapter-num">${idx + 1}</span>
                                <div class="chapter-badges">
                                    ${chap.featured ? '<span class="badge-tag badge-star">Priorité Brevet</span>' : ''}
                                    ${hasGeo ? '<span class="badge-tag badge-geo">Schémas SVG</span>' : ''}
                                    <span class="badge-tag">Leçon + ${chap.questions.length} Q.</span>
                                </div>
                            </div>
                            <h3 class="chapter-title">${chap.title}</h3>
                            <p class="chapter-desc">${chap.desc}</p>
                        </div>
                        <div class="chapter-footer">
                            <span>Ouvrir la fiche de leçon</span>
                            <span aria-hidden="true">→</span>
                        </div>
                    </button>
                `;
            }).join('');

            mainView.innerHTML = `
                <section class="anim-enter">
                    <button type="button" class="back-link" onclick="goHome()">
                        <span aria-hidden="true">←</span>
                        <span>Retour à l'accueil</span>
                    </button>
                    <h1 class="page-title">${subj.label}</h1>
                    <p class="page-subtitle">${subj.subtitle}</p>

                    <div class="chapters-grid">
                        ${cardsHTML}
                    </div>
                </section>
            `;
        }

        /* --- BLOCS COMMUNS DE FICHE DE LEÇON --- */
        function renderLessonBlocksHTML(chapter) {
            const { lesson } = chapter;
            const pointsHTML = lesson.points.map(pt => `<li>${pt}</li>`).join('');
            const diagramSVG = lesson.diagram ? getDiagramSVG(lesson.diagram) : null;

            const diagramBlock = diagramSVG ? `
                <div class="lesson-box box-diagram">
                    <h3 class="box-label">Schéma de référence</h3>
                    <div class="diagram-canvas">
                        ${diagramSVG}
                    </div>
                </div>
            ` : '';

            return `
                <div class="lesson-box box-essential">
                    <h3 class="box-label">L'essentiel à retenir</h3>
                    <ul class="lesson-list">${pointsHTML}</ul>
                </div>

                ${diagramBlock}

                <div class="lesson-box box-example">
                    <h3 class="box-label">Exemple type Brevet</h3>
                    <p class="lesson-text">${lesson.example}</p>
                </div>

                <div class="lesson-box box-tip">
                    <span class="tip-icon-circle" aria-hidden="true">!</span>
                    <div>
                        <h3 class="box-label">Astuce Brevet</h3>
                        <p class="lesson-text">${lesson.tip}</p>
                    </div>
                </div>
            `;
        }

        /* --- ÉCRAN 3 : FICHE DE LEÇON --- */
        function renderLesson() {
            const subj = APP_DATA[state.subject];
            const chapter = subj.chapters[state.chapterIdx];

            mainView.innerHTML = `
                <section class="anim-enter" style="max-width: 780px; margin: 0 auto;">
                    <div class="lesson-top-bar">
                        <button type="button" class="back-link" style="margin: 0;" onclick="openSubject('${state.subject}')">
                            <span aria-hidden="true">←</span>
                            <span>Retour aux chapitres de ${subj.label}</span>
                        </button>
                        <span class="step-badge">Fiche de leçon • Avant le quiz</span>
                    </div>

                    <article class="panel-card">
                        <div class="lesson-header">
                            <div>
                                <span class="lesson-kicker">${subj.label} • Chapitre ${state.chapterIdx + 1}</span>
                                <h1 class="page-title" style="margin: 0;">${chapter.title}</h1>
                            </div>
                            <button type="button" class="btn-ghost-warm" onclick="startQuizScreen(${state.chapterIdx})">
                                Aller au quiz directement →
                            </button>
                        </div>

                        <div class="lesson-blocks">
                            ${renderLessonBlocksHTML(chapter)}
                        </div>

                        <div class="lesson-cta-bar">
                            <span style="font-size: 0.9rem; color: var(--text-secondary); font-weight: 600;">
                                Prêt à tester tes connaissances sur ce chapitre, Elliot ?
                            </span>
                            <button type="button" class="btn-primary-warm" onclick="startQuizScreen(${state.chapterIdx})">
                                <span>Commencer le quiz</span>
                                <span aria-hidden="true">→</span>
                            </button>
                        </div>
                    </article>
                </section>
            `;
        }

        /* --- ÉCRAN 4 : QUIZ --- */
        function renderQuiz() {
            const subj = APP_DATA[state.subject];
            const chapter = subj.chapters[state.chapterIdx];
            const total = chapter.questions.length;
            const qIdx = state.questionIdx;
            const question = chapter.questions[qIdx];

            let goodSoFar = 0;
            state.answers.forEach((ans, i) => {
                if (ans === chapter.questions[i].correct) goodSoFar += 1;
            });

            const progressPct = Math.round(((qIdx + (state.answered ? 1 : 0)) / total) * 100);
            const qDiagramSVG = question.diagram ? getDiagramSVG(question.diagram) : null;

            const diagramHTML = qDiagramSVG ? `
                <div class="diagram-frame">
                    <div class="diagram-bar">
                        <span class="diagram-tag">Schéma géométrique</span>
                        <span class="diagram-note">Figure annotée</span>
                    </div>
                    <div class="diagram-canvas">
                        ${qDiagramSVG}
                    </div>
                </div>
            ` : '';

            const letters = ['A', 'B', 'C', 'D'];
            const optionsHTML = question.options.map((optText, idx) => {
                let cls = 'option-btn';
                let marker = '';

                if (state.answered) {
                    const chosen = state.answers[qIdx];
                    if (idx === question.correct) {
                        cls += ' is-correct';
                        marker = '<span aria-hidden="true" style="font-weight:800;">✓</span>';
                    } else if (idx === chosen) {
                        cls += ' is-wrong';
                        marker = '<span aria-hidden="true" style="font-weight:800;">✕</span>';
                    } else {
                        cls += ' is-dimmed';
                    }
                }

                return `
                    <button type="button" class="${cls}" ${state.answered ? 'disabled' : ''} onclick="submitAnswer(${idx})">
                        <span class="option-left">
                            <span class="option-letter">${letters[idx]}</span>
                            <span class="option-text">${optText}</span>
                        </span>
                        ${marker}
                    </button>
                `;
            }).join('');

            let feedbackHTML = '';
            if (state.answered) {
                const isRight = state.answers[qIdx] === question.correct;
                const isLast = qIdx + 1 >= total;
                feedbackHTML = `
                    <div class="feedback-box ${isRight ? 'ok' : 'ko'} anim-enter">
                        <h3 class="feedback-title">
                            ${isRight ? 'Bien joué Elliot, bonne réponse !' : 'Pas cette fois — voici l’explication :'}
                        </h3>
                        <p class="feedback-text">${question.explanation}</p>
                        <div class="feedback-actions">
                            <button type="button" class="btn-primary-warm" onclick="goNextQuestion()">
                                <span>${isLast ? 'Voir mon bilan sur 20' : 'Question suivante'}</span>
                                <span aria-hidden="true">→</span>
                            </button>
                        </div>
                    </div>
                `;
            }

            const shakeClass = (state.answered && state.lastWasWrong) ? 'anim-shake' : '';

            mainView.innerHTML = `
                <section class="anim-enter" style="max-width: 780px; margin: 0 auto;">
                    <div class="quiz-top-meta">
                        <button type="button" class="back-link" style="margin: 0;" onclick="openSubject('${state.subject}')">
                            <span aria-hidden="true">←</span>
                            <span>Chapitres</span>
                        </button>

                        <div class="quiz-actions-right">
                            <button type="button" class="btn-review-lesson" onclick="openLessonModal()">
                                <span aria-hidden="true">📖</span>
                                <span>Revoir la leçon</span>
                            </button>
                            <span class="score-pill">
                                Bonnes réponses : <strong>${goodSoFar} / ${total}</strong>
                            </span>
                        </div>
                    </div>

                    <article class="panel-card ${shakeClass}">
                        <div class="progress-wrap">
                            <div class="progress-labels">
                                <span>${chapter.title}</span>
                                <span>Question ${qIdx + 1} / ${total}</span>
                            </div>
                            <div class="progress-track" role="progressbar" aria-valuenow="${progressPct}" aria-valuemin="0" aria-valuemax="100">
                                <div class="progress-fill" style="width: ${progressPct}%;"></div>
                            </div>
                        </div>

                        <h1 class="question-prompt">${question.q}</h1>

                        ${diagramHTML}

                        <div class="options-list">
                            ${optionsHTML}
                        </div>

                        ${feedbackHTML}
                    </article>
                </section>
            `;
        }

        /* --- ÉCRAN 5 : BILAN FINAL SUR 20 --- */
        function renderResults() {
            const subj = APP_DATA[state.subject];
            const chapter = subj.chapters[state.chapterIdx];
            const total = chapter.questions.length;

            let goodCount = 0;
            chapter.questions.forEach((q, i) => {
                if (state.answers[i] === q.correct) goodCount += 1;
            });

            // Calcul de la note sur 20 (arrondi à 0,5 ou 0,1 près proprement)
            const rawNote = (goodCount / total) * 20;
            const noteSur20 = Number.isInteger(rawNote) ? rawNote : Math.round(rawNote * 10) / 10;

            let mention = '';
            let headline = '';
            let encouragement = '';

            if (noteSur20 >= 16) {
                mention = 'Mention Très Bien • Niveau Brevet';
                headline = `Excellent travail, Elliot !`;
                encouragement = `Tu obtiens ${noteSur20}/20 sur le chapitre « ${chapter.title} ». Tes bases sont solides pour le Brevet !`;
            } else if (noteSur20 >= 12) {
                mention = 'Bon niveau • Mention Assez Bien / Bien';
                headline = `Très bien joué, Elliot !`;
                encouragement = `Avec ${noteSur20}/20, tu maîtrises déjà l'essentiel. Parcours les explications ci-dessous pour viser le 20/20.`;
            } else if (noteSur20 >= 8) {
                mention = 'En progression • À consolider';
                headline = `Bon entraînement, Elliot !`;
                encouragement = `Tu as ${noteSur20}/20. Relis la fiche de leçon et les corrections détaillées avant de retenter ta chance.`;
            } else {
                mention = 'Premier essai • On continue ensemble';
                headline = `Accroche-toi, Elliot !`;
                encouragement = `Tu obtiens ${noteSur20}/20. Chaque erreur corrigée te rapproche du Brevet : relis bien la leçon puis recommence.`;
            }

            const recapHTML = chapter.questions.map((q, idx) => {
                const chosenIdx = state.answers[idx];
                const isOk = chosenIdx === q.correct;
                const chosenLabel = typeof chosenIdx === 'number' ? q.options[chosenIdx] : 'Aucune réponse';
                const rightLabel = q.options[q.correct];
                const qDiagram = q.diagram ? getDiagramSVG(q.diagram) : null;

                return `
                    <article class="review-item ${isOk ? 'ok' : 'ko'}">
                        <span class="badge-tag ${isOk ? 'badge-geo' : 'badge-star'}">
                            Question ${idx + 1} • ${isOk ? 'Bonne réponse' : 'À revoir'}
                        </span>

                        <h3 class="review-q-title">${q.q}</h3>

                        ${qDiagram ? `
                            <div class="diagram-canvas" style="max-width: 340px; margin-bottom: 14px;">
                                ${qDiagram}
                            </div>
                        ` : ''}

                        <div class="review-answers-grid">
                            <div class="ans-box ${isOk ? 'user-ok' : 'user-ko'}">
                                <small>Ta réponse</small>
                                <strong>${isOk ? '✓' : '✕'} ${chosenLabel}</strong>
                            </div>
                            <div class="ans-box right-ans">
                                <small>Bonne réponse</small>
                                <strong>✓ ${rightLabel}</strong>
                            </div>
                        </div>

                        <div class="review-exp">
                            <strong>Explication :</strong> ${q.explanation}
                        </div>
                    </article>
                `;
            }).join('');

            mainView.innerHTML = `
                <section class="anim-enter" style="max-width: 820px; margin: 0 auto;">
                    <div class="score-banner">
                        <div class="score-banner-top">
                            <div>
                                <div class="hero-badge" style="margin-bottom: 10px;">
                                    <span>${mention}</span>
                                </div>
                                <h1 class="hero-title" style="font-size: clamp(1.7rem, 3.6vw, 2.35rem); margin-bottom: 8px;">
                                    ${headline}
                                </h1>
                                <p class="hero-desc" style="font-size: 0.98rem;">
                                    ${encouragement}
                                </p>
                            </div>

                            <div class="grade-card">
                                <span class="grade-label">Note finale</span>
                                <div class="grade-value">${noteSur20}<span>/20</span></div>
                                <span class="grade-sub">${goodCount} / ${total} bonnes réponses</span>
                            </div>
                        </div>

                        <div class="score-actions">
                            <button type="button" class="btn-white-action" onclick="startQuizScreen(${state.chapterIdx})">
                                ↻ Refaire le quiz
                            </button>
                            <button type="button" class="btn-translucent-action" onclick="openLessonScreen(${state.chapterIdx})">
                                📖 Relire la leçon
                            </button>
                            <button type="button" class="btn-translucent-action" onclick="openSubject('${state.subject}')">
                                Retour aux chapitres
                            </button>
                            <button type="button" class="btn-translucent-action" onclick="goHome()">
                                Accueil
                            </button>
                        </div>
                    </div>

                    <div class="review-heading-row">
                        <h2 class="section-heading" style="margin: 0;">Récapitulatif détaillé</h2>
                        <span style="font-size: 0.85rem; color: var(--text-secondary); font-weight: 700;">
                            ${chapter.title} • ${total} questions
                        </span>
                    </div>

                    <div class="review-list">
                        ${recapHTML}
                    </div>
                </section>
            `;
        }

        // Initialisation au chargement de la page
        document.addEventListener('DOMContentLoaded', render);
    </script>
</body>
</html>