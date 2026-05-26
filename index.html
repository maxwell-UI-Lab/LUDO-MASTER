<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ludo King - Definitive Grand Edition</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: radial-gradient(circle at center, #1e272e 0%, #0a0e12 100%);
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            overflow-y: auto;
            padding: 20px;
            color: #ffffff;
        }

        /* --- Custom Scrollbar for Premium Look --- */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #11141a;
        }
        ::-webkit-scrollbar-thumb {
            background: #485460;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #ffa502;
        }

        /* --- Authentication Portal --- */
        .auth-overlay {
            position: fixed;
            inset: 0;
            background: rgba(10, 14, 18, 0.95);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .auth-card {
            background: linear-gradient(135deg, #2c3e50 0%, #1a252f 100%);
            padding: 35px;
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            width: 100%;
            max-width: 420px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.6);
        }

        .auth-card h2 {
            text-align: center;
            color: #ffa502;
            margin-bottom: 25px;
            font-size: 24px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .auth-group {
            margin-bottom: 18px;
            position: relative;
        }

        .auth-group label {
            display: block;
            font-size: 13px;
            color: #bdc3c7;
            margin-bottom: 6px;
            font-weight: 600;
        }

        .auth-input {
            width: 100%;
            padding: 12px;
            background: #11141a;
            border: 1px solid #485460;
            border-radius: 8px;
            color: white;
            font-size: 15px;
            outline: none;
            transition: border-color 0.2s;
        }

        .auth-input:focus {
            border-color: #ffa502;
        }

        .auth-toggle-links {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            margin-top: 15px;
        }

        .auth-link {
            color: #1e90ff;
            cursor: pointer;
            text-decoration: none;
        }
        .auth-link:hover { text-decoration: underline; }

        /* --- Game Lobby --- */
        .lobby-screen {
            display: none;
            background: linear-gradient(135deg, #1e272e 0%, #2f3640 100%);
            padding: 35px;
            border-radius: 24px;
            box-shadow: 0 25px 60px rgba(0,0,0,0.8);
            border: 1px solid rgba(255, 255, 255, 0.1);
            width: 100%;
            max-width: 980px;
            text-align: center;
        }

        .lobby-layout {
            display: grid;
            grid-template-columns: 1.2fr 1fr;
            gap: 30px;
            margin-top: 25px;
            text-align: left;
        }

        .lobby-screen h1 {
            font-size: 32px;
            color: #ffa502;
            text-shadow: 0 4px 15px rgba(255,165,2,0.4);
            letter-spacing: 1.5px;
        }

        .menu-section {
            margin-bottom: 18px;
        }

        .menu-section label {
            display: block;
            font-size: 13px;
            color: #bdc3c7;
            margin-bottom: 8px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .lobby-select {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            background: #11141a;
            border: 1px solid #485460;
            color: white;
            font-size: 15px;
            outline: none;
            cursor: pointer;
        }

        .grid-options {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
        }

        .option-btn {
            padding: 12px 10px;
            border-radius: 8px;
            border: 1px solid #485460;
            background: #11141a;
            color: white;
            font-weight: bold;
            cursor: pointer;
            text-align: center;
            font-size: 13px;
            transition: all 0.2s ease;
        }
        .option-btn:hover { background: #2f3640; transform: translateY(-1px); }
        .option-btn.selected {
            border-color: #ffa502;
            box-shadow: 0 0 12px rgba(255, 165, 2, 0.4);
        }
        .option-btn.sel-Red.selected { background: linear-gradient(135deg, #ff3838, #c0392b); color: white; border-color: white;}
        .option-btn.sel-Green.selected { background: linear-gradient(135deg, #2ed573, #20bf6b); color: white; border-color: white;}
        .option-btn.sel-Yellow.selected { background: linear-gradient(135deg, #ffd32a, #ffa502); color: black; border-color: black;}
        .option-btn.sel-Blue.selected { background: linear-gradient(135deg, #1e90ff, #3742fa); color: white; border-color: white;}

        .btn-primary {
            width: 100%;
            padding: 16px;
            background: linear-gradient(90deg, #ffa502, #ff793f);
            border: none;
            border-radius: 12px;
            color: white;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(255, 121, 63, 0.3);
            transition: all 0.2s ease;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 24px rgba(255, 121, 63, 0.5);
        }

        /* --- Matchmaking Overlay Screen --- */
        .mm-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(10, 14, 18, 0.96);
            z-index: 1500;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        .mm-box {
            background: #1a252f;
            border: 2px solid #ffa502;
            border-radius: 20px;
            padding: 40px;
            max-width: 480px;
            width: 90%;
            text-align: center;
            box-shadow: 0 15px 40px rgba(0,0,0,0.5);
        }
        .mm-loader {
            width: 60px;
            height: 60px;
            border: 5px solid #2c3e50;
            border-top: 5px solid #ffa502;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }
        .mm-player-slots {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin: 25px 0;
        }
        .mm-slot {
            width: 90px;
            padding: 12px 5px;
            background: #11141a;
            border: 1px solid #485460;
            border-radius: 8px;
            font-size: 11px;
            font-weight: bold;
            color: #bdc3c7;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            transition: all 0.3s ease;
        }
        .mm-slot.filled {
            border-color: #2ed573;
            color: #2ed573;
            background: rgba(46, 213, 115, 0.1);
            box-shadow: 0 0 10px rgba(46, 213, 115, 0.2);
        }
        .mm-cancel-btn {
            background: #c0392b;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            font-size: 13px;
            transition: background 0.2s;
        }
        .mm-cancel-btn:hover { background: #e74c3c; }

        /* --- Reward / Game Pass Component Box --- */
        .rewards-panel-card {
            background: rgba(17, 20, 26, 0.65);
            border-radius: 16px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 22px;
            display: flex;
            flex-direction: column;
        }

        .pass-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            padding-bottom: 12px;
            margin-bottom: 15px;
        }

        .pass-header h2 {
            font-size: 18px;
            color: #ffa502;
            letter-spacing: 0.5px;
        }

        .premium-badge {
            background: linear-gradient(135deg, #f1c40f, #f39c12);
            color: #000;
            padding: 5px 10px;
            border-radius: 6px;
            font-size: 11px;
            font-weight: bold;
            text-transform: uppercase;
            box-shadow: 0 0 10px rgba(241, 196, 15, 0.4);
        }

        .xp-bar-container {
            background: #2c3e50;
            border-radius: 10px;
            height: 22px;
            width: 100%;
            position: relative;
            overflow: hidden;
            margin-bottom: 18px;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .xp-bar-fill {
            background: linear-gradient(90deg, #2ed573, #26af56);
            height: 100%;
            width: 35%;
            transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .xp-text {
            position: absolute;
            inset: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 11px;
            font-weight: bold;
            color: #fff;
            text-shadow: 0 1px 2px rgba(0,0,0,0.8);
        }

        .challenges-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 18px;
        }

        .challenge-item {
            background: rgba(255,255,255,0.04);
            border-left: 4px solid #1e90ff;
            padding: 10px 14px;
            border-radius: 0 8px 8px 0;
            font-size: 13px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .challenge-item.completed {
            border-left-color: #2ed573;
            opacity: 0.6;
            background: rgba(46, 213, 115, 0.05);
        }

        .reward-track-scroller {
            display: flex;
            gap: 12px;
            overflow-x: auto;
            padding-bottom: 12px;
        }

        .reward-node {
            background: #1a252f;
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 12px;
            min-width: 110px;
            padding: 12px;
            text-align: center;
            position: relative;
            flex-shrink: 0;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        .reward-node.locked {
            opacity: 0.4;
        }

        .reward-node.premium-node {
            border-color: #f1c40f;
            background: linear-gradient(135deg, #1a252f 0%, #253342 100%);
            box-shadow: 0 4px 12px rgba(241, 196, 15, 0.1);
        }

        .reward-node h4 {
            font-size: 11px;
            color: #bdc3c7;
            margin-bottom: 6px;
        }

        .reward-node .icon {
            font-size: 24px;
            margin: 6px 0;
        }

        .claim-btn {
            width: 100%;
            padding: 6px;
            background: #2ed573;
            border: none;
            color: white;
            font-size: 11px;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.2s;
        }
        .claim-btn:hover:not(:disabled) { background: #26af56; }
        .claim-btn:disabled {
            background: #485460;
            cursor: not-allowed;
        }

        /* --- Gameplay Structural Layout --- */
        .game-wrapper {
            display: none;
            flex-direction: column;
            align-items: center;
            gap: 20px;
        }

        .top-navbar {
            display: flex;
            justify-content: space-between;
            width: 100%;
            background: rgba(255,255,255,0.06);
            padding: 14px 28px;
            border-radius: 14px;
            border: 1px solid rgba(255,255,255,0.1);
            align-items: center;
            min-width: 670px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
        }

        .stat-badge {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: bold;
            font-size: 15px;
        }

        .logout-btn {
            background: #c0392b;
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            font-size: 13px;
            transition: background 0.2s;
        }
        .logout-btn:hover { background: #e74c3c; }

        .game-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 25px;
            background: #2f3542;
            padding: 25px;
            border-radius: 28px;
            box-shadow: 0 30px 70px rgba(0,0,0,0.9);
            position: relative;
            border: 1px solid rgba(255,255,255,0.05);
        }

        /* --- Authentic 15x15 Ludo Board --- */
        #ludo-board {
            display: grid;
            grid-template-columns: repeat(15, 44px);
            grid-template-rows: repeat(15, 44px);
            background-color: #11141a;
            border: 14px solid #ffffff;
            border-radius: 12px;
            position: relative;
            box-shadow: 0 15px 40px rgba(0,0,0,0.6);
        }

        .cell {
            background-color: #ffffff;
            border: 1px solid #dfe4ea;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            flex-wrap: wrap;
            padding: 2px;
            gap: 2px;
        }

        /* High Graphical Depth Color Palettes */
        .red { background: radial-gradient(circle, #ff4757, #ff2e2e) !important; }
        .green { background: radial-gradient(circle, #2ed573, #10ac84) !important; }
        .yellow { background: radial-gradient(circle, #ffa502, #ff7f50) !important; }
        .blue { background: radial-gradient(circle, #1e90ff, #3742fa) !important; }

        /* White inner path accents for home tracks */
        .cell.red-home-lane { background: linear-gradient(135deg, #ff4757, #ff2e2e) !important; border: 1px solid #ffffff; }
        .cell.green-home-lane { background: linear-gradient(135deg, #2ed573, #10ac84) !important; border: 1px solid #ffffff; }
        .cell.yellow-home-lane { background: linear-gradient(135deg, #ffa502, #ff7f50) !important; border: 1px solid #ffffff; }
        .cell.blue-home-lane { background: linear-gradient(135deg, #1e90ff, #3742fa) !important; border: 1px solid #ffffff; }

        /* Safe Star Decorator */
        .cell.star-safe::after {
            content: "⭐";
            font-size: 20px;
            position: absolute;
            z-index: 1;
            color: #2c3e50;
            text-shadow: 0 1px 2px rgba(255,255,255,0.6);
        }
        
        /* Direct Layout Arrows */
        .cell.arrow-cell::after {
            font-size: 22px;
            font-weight: 900;
            position: absolute;
            z-index: 2;
            color: #ffffff;
            text-shadow: 0 2px 4px rgba(0,0,0,0.4);
        }
        .cell.red-start::after { content: "➔"; transform: rotate(0deg); left: 10px; }
        .cell.green-start::after { content: "➔"; transform: rotate(90deg); top: 10px; }
        .cell.yellow-start::after { content: "➔"; transform: rotate(180deg); right: 10px; }
        .cell.blue-start::after { content: "➔"; transform: rotate(270deg); bottom: 10px; }

        /* Triangle Center Goal */
        .center-container {
            grid-column: 7 / 10;
            grid-row: 7 / 10;
            display: grid;
            grid-template-columns: 1fr 1fr;
            grid-template-rows: 1fr 1fr;
            z-index: 6;
            width: 132px;
            height: 132px;
            background-color: #ffffff;
            border: 1px solid #bdc3c7;
            position: relative;
            box-shadow: 0 0 15px rgba(0,0,0,0.3);
        }

        .triangle { width: 100%; height: 100%; position: relative; display: flex; justify-content: center; align-items: center; font-weight: bold; font-size: 13px; color: white; text-shadow: 0 1px 4px rgba(0,0,0,0.8); }
        .tri-red { background: linear-gradient(135deg, #ff4757, #c0392b); clip-path: polygon(0% 0%, 100% 50%, 0% 100%); grid-column: 1; grid-row: 1 / span 2; padding-right: 35px; }
        .tri-green { background: linear-gradient(135deg, #2ed573, #20bf6b); clip-path: polygon(0% 0%, 50% 100%, 100% 0%); grid-column: 1 / span 2; grid-row: 1; padding-bottom: 35px; }
        .tri-yellow { background: linear-gradient(135deg, #ffd32a, #ffa502); clip-path: polygon(100% 0%, 0% 50%, 100% 100%); grid-column: 2; grid-row: 1 / span 2; padding-left: 35px; color: #000; text-shadow: 0 1px 1px rgba(255,255,255,0.5); }
        .tri-blue { background: linear-gradient(135deg, #1e90ff, #0652dd); clip-path: polygon(0% 100%, 50% 0%, 100% 100%); grid-column: 1 / span 2; grid-row: 2; padding-top: 35px; }

        /* Home Bases */
        .home-box { position: absolute; width: 264px; height: 264px; padding: 35px; z-index: 5; border: 1px solid #bdc3c7; opacity: 0.4; transition: opacity 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
        .home-box.active-player-base { opacity: 1 !important; box-shadow: inset 0 0 20px rgba(0,0,0,0.4); }
        .red-box { top: 0; left: 0; background: linear-gradient(135deg, #ff4757, #ff2e2e); }
        .green-box { top: 0; right: 0; background: linear-gradient(135deg, #2ed573, #10ac84); }
        .yellow-box { bottom: 0; right: 0; background: linear-gradient(135deg, #ffa502, #ff7f50); }
        .blue-box { bottom: 0; left: 0; background: linear-gradient(135deg, #1e90ff, #3742fa); }

        .inner-white-box {
            width: 100%; height: 100%; background: #ffffff; border-radius: 16px;
            display: grid; grid-template-columns: 1fr 1fr; grid-template-rows: 1fr 1fr;
            padding: 24px; gap: 24px; position: relative;
            box-shadow: inset 0 6px 14px rgba(0,0,0,0.2);
        }

        .player-coin-badge {
            position: absolute;
            top: -24px;
            left: 50%;
            transform: translateX(-50%);
            background: #11141a;
            padding: 4px 14px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            color: #ffa502;
            border: 1px solid rgba(255,255,255,0.15);
            white-space: nowrap;
            z-index: 10;
            box-shadow: 0 4px 10px rgba(0,0,0,0.4);
        }

        .token-holder { border-radius: 50%; display: flex; justify-content: center; align-items: center; width: 50px; height: 50px; background: #f1f2f6; border: 2px dashed #cbd5e1; box-shadow: inset 0 2px 5px rgba(0,0,0,0.05); }

        /* Tokens Upgraded Graphics */
        .token {
            width: 32px; height: 32px; border-radius: 50%; position: relative; cursor: pointer; z-index: 10;
            border: 2px solid white; box-shadow: 0 5px 8px rgba(0,0,0,0.4); transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .token::before {
            content: "";
            position: absolute;
            inset: 4px;
            border: 1.5px dashed rgba(255,255,255,0.6);
            border-radius: 50%;
        }
        .cell .token {
            width: 20px; height: 20px; border-width: 1.5px; box-shadow: 0 3px 5px rgba(0,0,0,0.3);
        }
        .cell .token::before { inset: 2px; border-width: 1px; }

        .token.red-piece { background: radial-gradient(circle at 35% 35%, #ff6b81, #ff4757, #b30000); }
        .token.green-piece { background: radial-gradient(circle at 35% 35%, #7bed9f, #2ed573, #006622); }
        .token.blue-piece { background: radial-gradient(circle at 35% 35%, #70a1ff, #1e90ff, #003399); }
        .token.yellow-piece { background: radial-gradient(circle at 35% 35%, #ffeaa7, #ffa502, #cc8800); }

        .token.playable {
            animation: bounceAnim 0.4s infinite alternate cubic-bezier(0.25, 0.46, 0.45, 0.94);
            box-shadow: 0 0 15px #ffffff, 0 8px 16px rgba(0,0,0,0.5);
            transform: scale(1.2);
            z-index: 20;
            border-color: #ffa502;
        }
        @keyframes bounceAnim { from { transform: translateY(0) scale(1.2); } to { transform: translateY(-8px) scale(1.2); } }

        /* Rolling Controls */
        .corner-dice-container {
            position: absolute; width: 46px; height: 46px; background: white; border-radius: 10px;
            display: flex; justify-content: center; align-items: center; font-size: 2.4rem; color: #2f3640;
            border: 3px solid #bdc3c7; cursor: pointer; z-index: 30; opacity: 0.1; pointer-events: none;
            box-shadow: 0 5px 10px rgba(0,0,0,0.4); transition: all 0.2s ease;
        }
        #dice-Red { top: 220px; left: 220px; }
        #dice-Green { top: 220px; right: 220px; }
        #dice-Yellow { bottom: 220px; right: 220px; }
        #dice-Blue { bottom: 220px; left: 220px; }

        .corner-dice-container.active-turn { opacity: 1 !important; pointer-events: auto !important; border-color: #ffa502 !important; transform: scale(1.15); box-shadow: 0 0 18px #ffa502; }
        .rolling { animation: spin 0.3s linear infinite; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        .status-feed {
            width: 100%; min-width: 670px; background: #11141a; border-radius: 14px; padding: 14px;
            font-size: 15px; text-align: center; color: #ffa502; border: 1px solid rgba(255,255,255,0.05);
            font-weight: bold; box-shadow: inset 0 2px 5px rgba(0,0,0,0.5);
        }

        /* --- Celebration Window Overlay --- */
        .victory-overlay {
            display: none; position: fixed; inset: 0; background: rgba(10, 14, 18, 0.95);
            z-index: 2000; flex-direction: column; justify-content: center; align-items: center; text-align: center;
            padding: 30px;
        }
        .victory-card { background: linear-gradient(135deg, #1e272e 0%, #2f3640 100%); border: 2px solid #ffa502; padding: 40px; border-radius: 24px; box-shadow: 0 0 50px rgba(255, 165, 2, 0.4); max-width: 450px; width: 100%; }
        .victory-card h2 { font-size: 32px; color: #ffa502; margin-bottom: 15px; text-transform: uppercase; letter-spacing: 2px; }
        .victory-card p { font-size: 16px; margin-bottom: 25px; color: #bdc3c7; line-height: 1.5; }

        /* --- Administrative Interface --- */
        .admin-trigger-btn {
            position: fixed; bottom: 20px; right: 20px; padding: 12px 20px;
            background: #8e44ad; color: white; border-radius: 30px; border: none;
            font-weight: bold; cursor: pointer; box-shadow: 0 5px 15px rgba(142,68,173,0.4);
            z-index: 100; transition: background 0.2s, transform 0.2s;
        }
        .admin-trigger-btn:hover { background: #9b59b6; transform: scale(1.05); }

        .admin-panel {
            display: none; position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: #2c3e50; border: 3px solid #8e44ad; padding: 25px; border-radius: 16px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.8); z-index: 101; width: 90%; max-width: 720px;
            max-height: 85vh; overflow-y: auto;
        }

        .admin-panel h2 { margin-bottom: 15px; font-size: 22px; color: #9b59b6; text-align: center; text-transform: uppercase; letter-spacing: 1px; }
        
        .admin-flex-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
        .admin-card-section { background: #1a252f; padding: 15px; border-radius: 10px; border: 1px solid rgba(255,255,255,0.05); }
        .admin-card-section h3 { font-size: 14px; margin-bottom: 10px; color: #ffa502; text-transform: uppercase; }

        .admin-row button {
            width: 100%; padding: 10px; background: #8e44ad; border: none; color: white;
            font-weight: bold; border-radius: 6px; cursor: pointer; margin-top: 5px; transition: background 0.2s;
        }
        .admin-row button:hover { background: #9b59b6; }

        .db-table-container { width: 100%; overflow-x: auto; background: #11141a; border-radius: 8px; margin-top: 10px; }
        .db-table { width: 100%; border-collapse: collapse; text-align: left; font-size: 12px; }
        .db-table th, .db-table td { padding: 10px; border-bottom: 1px solid #2c3e50; }
        .db-table th { background-color: #1a252f; color: #bdc3c7; }
        
        .action-btn-kick { background: #e67e22; color: white; border: none; padding: 4px 8px; border-radius: 4px; cursor: pointer; font-weight: bold; margin-right: 4px;}
        .action-btn-ban { background: #c0392b; color: white; border: none; padding: 4px 8px; border-radius: 4px; cursor: pointer; font-weight: bold;}
        .admin-close { background: #c0392b !important; margin-top: 15px !important; }
        .admin-close:hover { background: #e74c3c !important; }
    </style>
</head>
<body>

    <div class="mm-overlay" id="matchmaking-screen">
        <div class="mm-box">
            <h2 style="color: #ffa502; margin-bottom: 10px;">Searching Live Match Records</h2>
            <p style="font-size: 13px; color: #bdc3c7;" id="mm-status-text">Connecting to Global Game Routing Cluster...</p>
            <div class="mm-loader"></div>
            
            <div class="mm-player-slots" id="mm-slots-container">
                </div>

            <p style="font-size: 12px; color: #ff793f; margin-bottom: 20px;" id="mm-timer-announcer">Time elapsed: 0s (Max wait: 6s)</p>
            <button class="mm-cancel-btn" id="mm-cancel-search">Abort Request Queue</button>
        </div>
    </div>

    <div class="auth-overlay" id="auth-screen">
        <div class="auth-card" id="card-login">
            <h2>Sign In to Ludo Profile</h2>
            <div class="auth-group">
                <label>Player Username / Email</label>
                <input type="text" class="auth-input" id="login-user" placeholder="Enter registration handle">
            </div>
            <div class="auth-group">
                <label>Account Security Password</label>
                <input type="password" class="auth-input" id="login-pass" placeholder="••••••••">
            </div>
            <button class="btn-primary" style="padding:14px; font-size:16px;" id="action-login">Access Account Engine</button>
            <div class="auth-toggle-links">
                <span class="auth-link" id="go-forgot">Forgot Password?</span>
                <span class="auth-link" id="go-signup">Create ID Account</span>
            </div>
        </div>

        <div class="auth-card" id="card-signup" style="display: none;">
            <h2>Register Unique Player ID</h2>
            <div class="auth-group" id="signup-grid">
                <label>Create Unique Username</label>
                <input type="text" class="auth-input" id="signup-user" placeholder="e.g., Player_Pro">
                <div id="username-status" style="font-size: 12px; margin-top: 5px; font-weight: bold;"></div>
            </div>
            <div class="auth-group">
                <label>Recovery Gmail Address</label>
                <input type="email" class="auth-input" id="signup-email" placeholder="player@gmail.com">
            </div>
            <div class="auth-group">
                <label>Secure Security Password</label>
                <input type="password" class="auth-input" id="signup-pass" placeholder="••••••••">
            </div>
            <button class="btn-primary" style="padding:14px; font-size:16px;" id="action-signup">Build Player Record</button>
            <div class="auth-toggle-links">
                <span class="auth-link" style="width:100%; text-align:center;" id="back-to-login">Already have an ID? Login</span>
            </div>
        </div>

        <div class="auth-card" id="card-forgot" style="display: none;">
            <h2>Recover Account Records</h2>
            <p style="font-size:12px; color:#bdc3c7; margin-bottom:15px; text-align:center;">
                Enter your registered Gmail to decrypt and verify security parameters.
            </p>
            
            <div id="recovery-step-1">
                <div class="auth-group">
                    <label>Registered Gmail Address</label>
                    <input type="email" class="auth-input" id="recovery-email" placeholder="username@gmail.com">
                </div>
                <button class="btn-primary" style="padding:14px; font-size:16px;" id="action-recover-send">Dispatch OTP Token</button>
            </div>

            <div id="recovery-step-2" style="display: none; margin-top: 10px;">
                <div class="auth-group">
                    <label style="color: #ffa502;">Enter 6-Digit OTP Sent to Gmail</label>
                    <input type="text" class="auth-input" id="recovery-otp-input" placeholder="000000" maxlength="6" style="letter-spacing: 6px; text-align: center; font-size: 18px;">
                    <div id="otp-countdown" style="font-size: 11px; color: #bdc3c7; margin-top: 5px; text-align: right;">Token expires in: 60s</div>
                </div>
                <button class="btn-primary" style="padding:14px; font-size:16px; background: linear-gradient(90deg, #2ed573, #26af56);" id="action-verify-otp">Verify Identity Token</button>
            </div>

            <div id="recovery-step-3" style="display: none; margin-top: 10px;">
                <div class="auth-group">
                    <label>Establish New Secure Password</label>
                    <input type="password" class="auth-input" id="recovery-new-pass" placeholder="••••••••">
                </div>
                <button class="btn-primary" style="padding:14px; font-size:16px; background: linear-gradient(90deg, #1e90ff, #3742fa);" id="action-save-password">Update Security Registry</button>
            </div>

            <div class="auth-toggle-links">
                <span class="auth-link" style="width:100%; text-align:center; margin-top:10px;" id="cancel-recovery">Return to Security Terminal</span>
            </div>
        </div>
    </div>

    <div class="lobby-screen" id="lobby">
        <h1>🏆 LUDO GRAND CHAMPIONSHIP</h1>
        
        <div class="lobby-layout">
            <div>
                <div class="menu-section">
                    <label>Select Game Mode</label>
                    <select class="lobby-select" id="mode-select">
                        <option value="online">Global Matchmaking (Real Profile Sync)</option>
                        <option value="bot">Play vs AI Smart Bots Only</option>
                        <option value="offline">Local Pass & Play (Offline Mode)</option>
                    </select>
                </div>

                <div class="menu-section">
                    <label>Choose Room Capacity Players</label>
                    <div class="grid-options" id="count-options-wrapper">
                        <div class="option-btn" data-val="2">2 Players</div>
                        <div class="option-btn" data-val="3">3 Players</div>
                        <div class="option-btn selected" data-val="4">4 Players</div>
                    </div>
                </div>

                <div class="menu-section">
                    <label>Select Your Alignment Color</label>
                    <div class="grid-options" id="color-options-wrapper">
                        <div class="option-btn sel-Red selected" data-val="Red">🔴 Red</div>
                        <div class="option-btn sel-Green" data-val="Green">🟢 Green</div>
                        <div class="option-btn sel-Yellow" data-val="Yellow">🟡 Yellow</div>
                        <div class="option-btn sel-Blue" data-val="Blue">🔵 Blue</div>
                    </div>
                </div>

                <div class="menu-section">
                    <label>Select Entry Prize Pool Stakes</label>
                    <select class="lobby-select" id="prize-select">
                        <option value="500">🪙 500 Coins (Prize: Match Stake)</option>
                        <option value="2000">🪙 2,000 Coins (Prize: Match Stake)</option>
                        <option value="10000">🪙 10,000 Coins (Prize: Match Stake)</option>
                    </select>
                </div>

                <button class="btn-primary" id="start-game-btn" style="margin-top: 5px;">Enter Matchmaking Matrix</button>
            </div>

            <div class="rewards-panel-card">
                <div class="pass-header">
                    <h2>Arena Grand Pass</h2>
                    <div id="pass-status-badge" class="premium-badge" style="background:#7f8c8d; color:white;">Free Track</div>
                </div>

                <div style="display:flex; justify-content:space-between; font-size:12px; margin-bottom:5px; font-weight:bold;">
                    <span>Pass Tier: <span id="pass-tier-txt" style="color:#ffa502;">1</span></span>
                    <span id="pass-xp-raw" style="color:#bdc3c7;">35 / 100 XP</span>
                </div>
                <div class="xp-bar-container">
                    <div class="xp-bar-fill" id="pass-xp-fill"></div>
                    <div class="xp-text" id="pass-xp-percentage">35%</div>
                </div>

                <div class="challenges-list">
                    <div class="challenge-item" id="chk-six">
                        <span>🎲 Roll "6" three times in a match</span>
                        <span style="color:#ffa502; font-weight:bold;">+40 XP</span>
                    </div>
                    <div class="challenge-item" id="chk-kill">
                        <span>💥 Capture an enemy token asset</span>
                        <span style="color:#ffa502; font-weight:bold;">+60 XP</span>
                    </div>
                </div>

                <div class="reward-track-scroller" id="rewards-scroller-track">
                    </div>
                
                <button id="buy-premium-pass-btn" class="btn-primary" style="padding:10px; font-size:12px; background:linear-gradient(90deg, #f1c40f, #f39c12); color:#000; margin-top:8px;">
                    👑 Upgrade Premium Pass (💎 10 Diamonds)
                </button>
            </div>
        </div>
    </div>

    <div class="victory-overlay" id="victory-screen">
        <div class="victory-card">
            <h2 id="victory-title">Match Concluded!</h2>
            <p id="victory-desc">A player has dominated the board matrix and claimed the pool bounty stakes!</p>
            <button class="btn-primary" id="victory-payout-btn">Collect & Return to Lobby</button>
        </div>
    </div>

    <div class="game-wrapper" id="game-frame">
        <div class="top-navbar">
            <div class="stat-badge" style="color:#ffa502;">👤 ID: <span id="user-role-view" style="color:white; margin-left:4px;">Guest</span></div>
            <div class="stat-badge">💰 Pool: <span id="current-pool-view" style="color:#2ed573;">0</span></div>
            <div class="stat-badge">🪙 Coins: <span id="wallet-coins" style="color:#ffd32a;">1,500</span></div>
            <div class="stat-badge">💎 Diamonds: <span id="wallet-diamonds" style="color:#1e90ff;">20</span></div>
            <button class="logout-btn" id="btn-logout-session">Exit Session</button>
        </div>

        <div class="game-container">
            <div id="ludo-board">
                <div class="corner-dice-container" id="dice-Red">⚀</div>
                <div class="corner-dice-container" id="dice-Green">⚀</div>
                <div class="corner-dice-container" id="dice-Yellow">⚀</div>
                <div class="corner-dice-container" id="dice-Blue">⚀</div>

                <div class="center-container">
                    <div class="triangle tri-red" id="score-Red">0/4</div>
                    <div class="triangle tri-green" id="score-Green">0/4</div>
                    <div class="triangle tri-yellow" id="score-Yellow">0/4</div>
                    <div class="triangle tri-blue" id="score-Blue">0/4</div>
                </div>

                <div class="home-box red-box" id="base-Red">
                    <div class="inner-white-box">
                        <div class="player-coin-badge">🔴 <span id="lbl-Red">Red</span>: 🪙<span id="board-coins-Red">1500</span></div>
                        <div class="token-holder" id="r-slot-0"></div><div class="token-holder" id="r-slot-1"></div><div class="token-holder" id="r-slot-2"></div><div class="token-holder" id="r-slot-3"></div>
                    </div>
                </div>
                
                <div class="home-box green-box" id="base-Green">
                    <div class="inner-white-box">
                        <div class="player-coin-badge">🟢 <span id="lbl-Green">Green</span>: 🪙<span id="board-coins-Green">1500</span></div>
                        <div class="token-holder" id="g-slot-0"></div><div class="token-holder" id="g-slot-1"></div><div class="token-holder" id="g-slot-2"></div><div class="token-holder" id="g-slot-3"></div>
                    </div>
                </div>
                
                <div class="home-box yellow-box" id="base-Yellow">
                    <div class="inner-white-box">
                        <div class="player-coin-badge">🟡 <span id="lbl-Yellow">Yellow</span>: 🪙<span id="board-coins-Yellow">1500</span></div>
                        <div class="token-holder" id="y-slot-0"></div><div class="token-holder" id="y-slot-1"></div><div class="token-holder" id="y-slot-2"></div><div class="token-holder" id="y-slot-3"></div>
                    </div>
                </div>

                <div class="home-box blue-box" id="base-Blue">
                    <div class="inner-white-box">
                        <div class="player-coin-badge">🔵 <span id="lbl-Blue">Blue</span>: 🪙<span id="board-coins-Blue">1500</span></div>
                        <div class="token-holder" id="b-slot-0"></div><div class="token-holder" id="b-slot-1"></div><div class="token-holder" id="b-slot-2"></div><div class="token-holder" id="b-slot-3"></div>
                    </div>
                </div>
            </div>
        </div>

        <div class="status-feed" id="live-alert-feed">Welcome to the Arena Floor!</div>
    </div>

    <button class="admin-trigger-btn" id="open-admin-btn">🔑 Control Center</button>

    <div class="admin-panel" id="admin-panel-ui">
        <h2>System Administration Terminal</h2>
        
        <div class="admin-flex-grid">
            <div class="admin-card-section admin-row">
                <h3>Cheat Modifiers</h3>
                <button id="admin-godmode-btn">💫 Inject Unlimited Wealth</button>
                <button id="admin-force-six">🎲 Force Active Roll to [6]</button>
                <button id="admin-donate-btn">🎁 Drop 50,000 Coins to Pool</button>
            </div>
            
            <div class="admin-card-section">
                <h3>Live Server State</h3>
                <p style="font-size:13px; color:#bdc3c7; margin-bottom:6px;">Active Session: <span id="srv-user" style="color:white; font-weight:bold;">None</span></p>
                <p style="font-size:13px; color:#bdc3c7; margin-bottom:6px;">Room Match: <span id="srv-mode" style="color:white; font-weight:bold;">Offline Lobby</span></p>
                <p style="font-size:13px; color:#bdc3c7;">Table Stack: <span id="srv-pool" style="color:#2ed573; font-weight:bold;">0 Coins</span></p>
            </div>
        </div>

        <div class="admin-card-section">
            <h3>🛡️ Live Database Registry Monitor</h3>
            <div class="db-table-container">
                <table class="db-table">
                    <thead>
                        <tr>
                            <th>Player ID</th>
                            <th>Cleartext Pass</th>
                            <th>Linked Email</th>
                            <th>Coins Balance</th>
                            <th>Control Access</th>
                        </tr>
                    </thead>
                    <tbody id="admin-db-rows"></tbody>
                </table>
            </div>
        </div>

        <button class="admin-row admin-close" style="width:100%;" id="close-admin-btn">Exit Terminal</button>
    </div>

    <script>
        document.addEventListener("DOMContentLoaded", () => {
            const board = document.getElementById("ludo-board");
            const cellsMatrix = [];
            
            // Match Configuration Hooks
            let gameMode = 'online';
            let chosenPlayerCount = 4;
            let chosenHumanColor = 'Red';
            
            let entryFee = 500;
            let currentPool = 0;
            let isAdmin = false;
            let isAnimating = false;

            let playerCoins = 1500;
            let playerDiamonds = 20;

            // Battle Pass Tracker Elements
            let playerPassXP = 35;
            let playerPassTier = 1;
            let isPremiumUnlocked = false;
            let claimedRewardsRegistry = []; 

            // Objective Status Quests
            let matchSixesCount = 0;
            let matchKillAchieved = false;

            let playerBalances = { Red: 1500, Green: 1500, Yellow: 1500, Blue: 1500 };
            
            let boardPlayersIdentity = {
                Red: { type: 'bot', label: 'Bot_Red' },
                Green: { type: 'bot', label: 'Bot_Green' },
                Yellow: { type: 'bot', label: 'Bot_Yellow' },
                Blue: { type: 'bot', label: 'Bot_Blue' }
            };

            const gamePassRewards = [
                { id: 1, tier: 1, name: "Starter Pack", amt: 250, type: "coins", icon: "🪙", premium: false },
                { id: 2, tier: 1, name: "VIP Bonus", amt: 5, type: "diamonds", icon: "💎", premium: true },
                { id: 3, tier: 2, name: "Combat Stash", amt: 600, type: "coins", icon: "🪙", premium: false },
                { id: 4, tier: 2, name: "Elite Crystals", amt: 12, type: "diamonds", icon: "💎", premium: true },
                { id: 5, tier: 3, name: "Champion Chest", amt: 1500, type: "coins", icon: "🪙", premium: false },
                { id: 6, tier: 3, name: "Grand Trove", amt: 30, type: "diamonds", icon: "💎", premium: true }
            ];

            let registeredUsers = {
                "admin": { pass: "admin123", email: "admin@gmail.com", coins: "∞", diamonds: "∞", banned: false },
                "player1": { pass: "ludo123", email: "pro@gmail.com", coins: 1500, diamonds: 20, banned: false },
                "guest_pro": { pass: "secret77", email: "guest@gmail.com", coins: 8900, diamonds: 45, banned: false }
            };
            let loggedInUser = null;

            let generatedOTP = null;
            let targetRecoveryUser = null;
            let otpTimerInterval = null;
            let otpTimeRemaining = 60;
            let matchmakingTimerInterval = null;

            const fakeUsernamesPool = [
                "LudoMaster_99", "AlphaPawn", "DiceRollerKing", "ShadowStriker", 
                "TokenAnnihilator", "SuperStriker", "LudoLord", "PawnStar_Pro", 
                "CriticalRoll", "VictorySeeker", "TacticalGamer", "ApexPlayer"
            ];

            // Handle Selector Button Selection Interfaces
            document.querySelectorAll('#count-options-wrapper .option-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('#count-options-wrapper .option-btn').forEach(b => b.classList.remove('selected'));
                    this.classList.add('selected');
                    chosenPlayerCount = parseInt(this.dataset.val);
                });
            });

            document.querySelectorAll('#color-options-wrapper .option-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('#color-options-wrapper .option-btn').forEach(b => b.classList.remove('selected'));
                    this.classList.add('selected');
                    chosenHumanColor = this.dataset.val;
                });
            });

            function syncCoinDisplays() {
                if(isAdmin) {
                    document.getElementById('wallet-coins').innerText = "∞";
                    document.getElementById('wallet-diamonds').innerText = "∞";
                    playerBalances[chosenHumanColor] = "∞";
                } else {
                    document.getElementById('wallet-coins').innerText = playerCoins;
                    document.getElementById('wallet-diamonds').innerText = playerDiamonds;
                    playerBalances[chosenHumanColor] = playerCoins; 
                }
                
                players.forEach(p => {
                    const el = document.getElementById(`board-coins-${p}`);
                    if(el) el.innerText = playerBalances[p];
                });
                
                renderGamePassSystem();
            }

            function renderGamePassSystem() {
                document.getElementById('pass-tier-txt').innerText = playerPassTier;
                document.getElementById('pass-xp-raw').innerText = `${playerPassXP} / 100 XP`;
                
                const percentage = Math.min(100, playerPassXP);
                document.getElementById('pass-xp-fill').style.width = `${percentage}%`;
                document.getElementById('pass-xp-percentage').innerText = `${percentage}%`;

                if (matchSixesCount >= 3) document.getElementById('chk-six').classList.add('completed');
                else document.getElementById('chk-six').classList.remove('completed');

                if (matchKillAchieved) document.getElementById('chk-kill').classList.add('completed');
                else document.getElementById('chk-kill').classList.remove('completed');

                if (isPremiumUnlocked) {
                    const badge = document.getElementById('pass-status-badge');
                    badge.innerText = "Premium Pass";
                    badge.style.background = "linear-gradient(135deg, #f1c40f, #f39c12)";
                    badge.style.color = "#000";
                    document.getElementById('buy-premium-pass-btn').style.display = "none";
                } else {
                    const badge = document.getElementById('pass-status-badge');
                    badge.innerText = "Free Track";
                    badge.style.background = "#7f8c8d";
                    badge.style.color = "white";
                    document.getElementById('buy-premium-pass-btn').style.display = "block";
                }

                const scroller = document.getElementById('rewards-scroller-track');
                scroller.innerHTML = "";

                gamePassRewards.forEach(node => {
                    const div = document.createElement('div');
                    div.classList.add('reward-node');
                    if (node.premium) div.classList.add('premium-node');

                    const isTierLocked = playerPassTier < node.tier;
                    const isPremLocked = node.premium && !isPremiumUnlocked;
                    const isClaimed = claimedRewardsRegistry.includes(node.id);

                    if (isTierLocked || isPremLocked) div.classList.add('locked');

                    let buttonHtml = "";
                    if (isClaimed) {
                        buttonHtml = `<button class="claim-btn" disabled>Claimed</button>`;
                    } else if (isTierLocked) {
                        buttonHtml = `<button class="claim-btn" disabled style="background:#57606f;">Tier ${node.tier}</button>`;
                    } else if (isPremLocked) {
                        buttonHtml = `<button class="claim-btn" disabled style="background:#d35400;">Premium</button>`;
                    } else {
                        buttonHtml = `<button class="claim-btn" data-id="${node.id}">Claim</button>`;
                    }

                    div.innerHTML = `
                        <h4>${node.name}</h4>
                        <div class="icon">${node.icon}</div>
                        <div style="font-size:11px; margin-bottom:6px; font-weight:bold; color:#ffa502;">+ ${node.amt}</div>
                        ${buttonHtml}
                    `;
                    scroller.appendChild(div);
                });

                document.querySelectorAll('.claim-btn:not(:disabled)').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        claimRewardNodeItem(parseInt(e.target.dataset.id));
                    });
                });
            }

            function claimRewardNodeItem(id) {
                const reward = gamePassRewards.find(r => r.id === id);
                if (!reward || claimedRewardsRegistry.includes(id)) return;

                claimedRewardsRegistry.push(id);
                if (!isAdmin) {
                    if (reward.type === "coins") playerCoins += reward.amt;
                    if (reward.type === "diamonds") playerDiamonds += reward.amt;
                }
                playSpecialSound();
                alert(`🎁 Claimed Reward: Opened "${reward.name}" and received ${reward.amt} ${reward.type}!`);
                syncCoinDisplays();
            }

            document.getElementById('buy-premium-pass-btn').addEventListener('click', () => {
                if (isPremiumUnlocked) return;
                if (!isAdmin && playerDiamonds < 10) {
                    alert("❌ Insufficient Diamonds!");
                    return;
                }
                if (!isAdmin) playerDiamonds -= 10;
                isPremiumUnlocked = true;
                playSpecialSound();
                alert("👑 Premium Access Unlocked!");
                syncCoinDisplays();
            });

            function awardProgressXP(amount) {
                playerPassXP += amount;
                while (playerPassXP >= 100) {
                    playerPassXP -= 100;
                    playerPassTier++;
                    playSpecialSound();
                    alert(`🎉 Pass Ranked Up! reached Level ${playerPassTier}!`);
                }
                syncCoinDisplays();
            }

            // --- Authentication Flow ---
            document.getElementById('go-signup').addEventListener('click', () => {
                document.getElementById('card-login').style.display = 'none';
                document.getElementById('card-signup').style.display = 'block';
            });
            document.getElementById('back-to-login').addEventListener('click', () => {
                document.getElementById('card-signup').style.display = 'none';
                document.getElementById('card-login').style.display = 'block';
            });
            document.getElementById('go-forgot').addEventListener('click', () => {
                document.getElementById('card-login').style.display = 'none';
                document.getElementById('card-forgot').style.display = 'block';
            });

            document.getElementById('signup-user').addEventListener('input', (e) => {
                const desiredUser = e.target.value.trim();
                const statusDiv = document.getElementById('username-status');
                if (!desiredUser) { statusDiv.innerText = ""; return; }
                if (Object.keys(registeredUsers).some(u => u.toLowerCase() === desiredUser.toLowerCase())) {
                    statusDiv.innerText = `✗ Unavailable`; statusDiv.style.color = "#ff3838";
                } else {
                    statusDiv.innerText = `✓ Available`; statusDiv.style.color = "#2ed573";
                }
            });

            document.getElementById('signup-user').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('signup-email').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('signup-pass').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('login-user').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('login-pass').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('recovery-email').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('recovery-otp-input').addEventListener('keydown', (e) => { e.stopPropagation(); });
            document.getElementById('recovery-new-pass').addEventListener('keydown', (e) => { e.stopPropagation(); });

            document.getElementById('action-signup').addEventListener('click', () => {
                const user = document.getElementById('signup-user').value.trim();
                const email = document.getElementById('signup-email').value.trim();
                const pass = document.getElementById('signup-pass').value.trim();
                if(!user || !email || !pass) return alert("⚠️ Complete fields!");
                registeredUsers[user] = { pass, email, coins: 1500, diamonds: 20, banned: false };
                alert("✅ Registered successfully.");
                document.getElementById('card-signup').style.display = 'none';
                document.getElementById('card-login').style.display = 'block';
                updateAdminLiveMonitor();
            });

            document.getElementById('action-login').addEventListener('click', () => {
                const user = document.getElementById('login-user').value.trim();
                const pass = document.getElementById('login-pass').value.trim();

                if(registeredUsers[user] && registeredUsers[user].pass === pass) {
                    if(registeredUsers[user].banned) return alert("🚨 Banned!");
                    loggedInUser = user;
                    document.getElementById('user-role-view').innerText = user.toUpperCase();
                    if(user === "admin") {
                        isAdmin = true; document.getElementById('user-role-view').style.color = "#9b59b6";
                    } else {
                        playerCoins = registeredUsers[user].coins;
                        playerDiamonds = registeredUsers[user].diamonds;
                    }
                    syncCoinDisplays();
                    document.getElementById('auth-screen').style.display = 'none';
                    document.getElementById('lobby').style.display = 'block';
                    updateAdminLiveMonitor();
                } else {
                    alert("❌ Invalid credentials!");
                }
            });

            document.getElementById('btn-logout-session').addEventListener('click', () => { forceLogOutActivePlayer(); });

            function forceLogOutActivePlayer() {
                if(loggedInUser && loggedInUser !== "admin") {
                    registeredUsers[loggedInUser].coins = playerCoins;
                    registeredUsers[loggedInUser].diamonds = playerDiamonds;
                }
                loggedInUser = null; isAdmin = false;
                document.getElementById('game-frame').style.display = 'none';
                document.getElementById('lobby').style.display = 'none';
                document.getElementById('auth-screen').style.display = 'flex';
                updateAdminLiveMonitor();
            }

            // --- Recovery Systems ---
            document.getElementById('action-recover-send').addEventListener('click', () => {
                const emailInput = document.getElementById('recovery-email').value.trim().toLowerCase();
                const accountUser = Object.keys(registeredUsers).find(u => registeredUsers[u].email.toLowerCase() === emailInput);
                if (!accountUser) return alert("❌ Not found!");

                targetRecoveryUser = accountUser;
                generatedOTP = Math.floor(100000 + Math.random() * 900000).toString();
                console.log(`[OTP] Token generated: ${generatedOTP}`);
                alert(`✉️ OTP Dispatched to Gmail.\n\n(Dev shortcut code: ${generatedOTP})`);
                
                document.getElementById('recovery-step-1').style.display = 'none';
                document.getElementById('recovery-step-2').style.display = 'block';
                startOTPColdownTimer();
            });

            document.getElementById('action-verify-otp').addEventListener('click', () => {
                if (document.getElementById('recovery-otp-input').value.trim() === generatedOTP) {
                    clearInterval(otpTimerInterval);
                    document.getElementById('recovery-step-2').style.display = 'none';
                    document.getElementById('recovery-step-3').style.display = 'block';
                } else { alert("❌ Invalid key."); }
            });

            document.getElementById('action-save-password').addEventListener('click', () => {
                const np = document.getElementById('recovery-new-pass').value.trim();
                if (np.length < 4) return alert("⚠️ Password too short.");
                registeredUsers[targetRecoveryUser].pass = np;
                alert("🎉 Password updated successfully.");
                resetRecoverySystem();
                updateAdminLiveMonitor();
            });

            function startOTPColdownTimer() {
                otpTimeRemaining = 60;
                clearInterval(otpTimerInterval);
                otpTimerInterval = setInterval(() => {
                    otpTimeRemaining--;
                    document.getElementById('otp-countdown').innerText = `Token expires in: ${otpTimeRemaining}s`;
                    if (otpTimeRemaining <= 0) {
                        clearInterval(otpTimerInterval);
                        document.getElementById('otp-countdown').innerText = "🔴 Expired!";
                    }
                }, 1000);
            }

            function resetRecoverySystem() {
                clearInterval(otpTimerInterval);
                document.getElementById('recovery-step-1').style.display = 'block';
                document.getElementById('recovery-step-2').style.display = 'none';
                document.getElementById('recovery-step-3').style.display = 'none';
                document.getElementById('card-forgot').style.display = 'none';
                document.getElementById('card-login').style.display = 'block';
            }
            document.getElementById('cancel-recovery').addEventListener('click', resetRecoverySystem);

            // --- Admin Core Control Panel Hooks ---
            document.getElementById('open-admin-btn').addEventListener('click', () => {
                const token = prompt("🔑 Entry Token Password:");
                if(token === "master7071" || token === "admin123") {
                    updateAdminLiveMonitor();
                    document.getElementById('admin-panel-ui').style.display = 'block';
                }
            });
            document.getElementById('close-admin-btn').addEventListener('click', () => { document.getElementById('admin-panel-ui').style.display = 'none'; });

            function updateAdminLiveMonitor() {
                document.getElementById('srv-user').innerText = loggedInUser ? loggedInUser.toUpperCase() : "None";
                document.getElementById('srv-mode').innerText = loggedInUser ? gameMode.toUpperCase() : "Offline Lobby";
                document.getElementById('srv-pool').innerText = `${currentPool} Coins`;
                const tbody = document.getElementById('admin-db-rows'); tbody.innerHTML = ""; 

                Object.keys(registeredUsers).forEach(username => {
                    const rec = registeredUsers[username];
                    const tr = document.createElement('tr');
                    if(rec.banned) tr.style.backgroundColor = "rgba(192, 41, 43,0.1)";
                    tr.innerHTML = `
                        <td><b>${username}</b></td>
                        <td style="color:#2ed573; font-weight:bold;">${rec.pass}</td>
                        <td>${rec.email}</td>
                        <td>🪙 ${rec.coins}</td>
                        <td>
                            ${username==='admin'?'':`<button class="action-btn-kick" data-user="${username}">Kick</button><button class="action-btn-ban" data-user="${username}">${rec.banned?'Unban':'Ban'}</button>`}
                        </td>
                    `;
                    tbody.appendChild(tr);
                });

                document.querySelectorAll('.action-btn-kick').forEach(b => b.addEventListener('click', (e) => {
                    if(loggedInUser === e.target.dataset.user) forceLogOutActivePlayer();
                    updateAdminLiveMonitor();
                }));
                document.querySelectorAll('.action-btn-ban').forEach(b => b.addEventListener('click', (e) => {
                    registeredUsers[e.target.dataset.user].banned = !registeredUsers[e.target.dataset.user].banned;
                    if(loggedInUser === e.target.dataset.user) forceLogOutActivePlayer();
                    updateAdminLiveMonitor();
                }));
            }

            // --- Sound Engine ---
            let audioCtx = null;
            function initAudio() { if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)(); }
            function playDiceSound() {
                initAudio(); const now = audioCtx.currentTime;
                for (let i = 0; i < 6; i++) {
                    const osc = audioCtx.createOscillator(); const gain = audioCtx.createGain();
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(150 + Math.random() * 250, now + i * 0.05);
                    gain.gain.setValueAtTime(0.1, now + i * 0.05); gain.gain.exponentialRampToValueAtTime(0.01, now + (i + 1) * 0.05);
                    osc.connect(gain); gain.connect(audioCtx.destination); osc.start(now + i * 0.05); osc.stop(now + (i + 1) * 0.05);
                }
            }
            function playMoveSound() {
                initAudio(); const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator(); const gain = audioCtx.createGain();
                osc.type = 'sine'; osc.frequency.setValueAtTime(350, now); osc.frequency.exponentialRampToValueAtTime(180, now + 0.1);
                gain.gain.setValueAtTime(0.2, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);
                osc.connect(gain); gain.connect(audioCtx.destination); osc.start(now); osc.stop(now + 0.1);
            }
            function playCaptureSound() {
                initAudio(); const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator(); const gain = audioCtx.createGain();
                osc.type = 'sawtooth'; osc.frequency.setValueAtTime(120, now); osc.frequency.linearRampToValueAtTime(60, now + 0.4);
                gain.gain.setValueAtTime(0.3, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
                osc.connect(gain); gain.connect(audioCtx.destination); osc.start(now); osc.stop(now + 0.4);
            }
            function playSpecialSound() {
                initAudio(); const now = audioCtx.currentTime;
                [523, 659, 783].forEach((f, i) => {
                    const osc = audioCtx.createOscillator(); const gain = audioCtx.createGain();
                    osc.type = 'sine'; osc.frequency.setValueAtTime(f, now + (i * 0.08));
                    gain.gain.setValueAtTime(0.15, now + (i * 0.08)); gain.gain.exponentialRampToValueAtTime(0.01, now + (i * 0.08) + 0.2);
                    osc.connect(gain); gain.connect(audioCtx.destination); osc.start(now + (i * 0.08)); osc.stop(now + (i * 0.08) + 0.2);
                });
            }

            // --- Cheats Injections ---
            document.getElementById('admin-godmode-btn').addEventListener('click', () => {
                isAdmin = true; document.getElementById('user-role-view').innerText = "👑 ADMIN";
                document.getElementById('user-role-view').style.color = "#9b59b6"; playSpecialSound(); syncCoinDisplays();
            });
            document.getElementById('admin-force-six').addEventListener('click', () => {
                currentRoll = 6; hasMoved = false; const activePlayer = players[currentTurn];
                const dNode = document.getElementById(`dice-${activePlayer}`);
                if (dNode) dNode.innerText = '⚅';
                tokensState[activePlayer].forEach(token => {
                    if (token.pos === -1 || token.pos + currentRoll <= 57) token.el.classList.add('playable');
                });
                document.getElementById('admin-panel-ui').style.display = 'none';
            });
            document.getElementById('admin-donate-btn').addEventListener('click', () => {
                currentPool += 50000; document.getElementById('current-pool-view').innerText = currentPool; playSpecialSound();
            });

            // --- MAP DESIGN GENERATOR MATRIX LOOP ---
            for (let r = 0; r < 15; r++) {
                cellsMatrix[r] = [];
                for (let c = 0; c < 15; c++) {
                    if (r >= 6 && r <= 8 && c >= 6 && c <= 8) { cellsMatrix[r][c] = null; continue; }
                    const cell = document.createElement("div"); cell.classList.add("cell");
                    cell.dataset.row = r; cell.dataset.col = c;
                    
                    if (r < 6 && c < 6) cell.classList.add("red");
                    else if (r < 6 && c > 8) cell.classList.add("green");
                    else if (r > 8 && c > 8) cell.classList.add("yellow");
                    else if (r > 8 && c < 6) cell.classList.add("blue");
                    
                    else if (r === 7 && c > 0 && c < 6) cell.classList.add("red-home-lane");
                    else if (c === 7 && r > 0 && r < 6) cell.classList.add("green-home-lane");
                    else if (r === 7 && c > 8 && c < 14) cell.classList.add("yellow-home-lane");
                    else if (c === 7 && r > 8 && r < 14) cell.classList.add("blue-home-lane");
                    
                    if (r === 6 && c === 1) cell.classList.add("red", "arrow-cell", "red-start");
                    else if (r === 1 && c === 8) cell.classList.add("green", "arrow-cell", "green-start");
                    else if (r === 8 && c === 13) cell.classList.add("yellow", "arrow-cell", "yellow-start");
                    else if (r === 13 && c === 6) cell.classList.add("blue", "arrow-cell", "blue-start");
                    
                    if ((r === 6 && c === 2) || (r === 8 && c === 2) || 
                        (r === 2 && c === 6) || (r === 2 && c === 8) || 
                        (r === 6 && c === 12) || (r === 8 && c === 12) || 
                        (r === 12 && c === 6) || (r === 12 && c === 8)) {
                        cell.classList.add("star-safe");
                    }
                    board.appendChild(cell); cellsMatrix[r][c] = cell;
                }
            }

            const globalPath = [
                {r:6,c:0},{r:6,c:1},{r:6,c:2},{r:6,c:3},{r:6,c:4},{r:6,c:5},
                {r:5,c:6},{r:4,c:6},{r:3,c:6},{r:2,c:6},{r:1,c:6},{r:0,c:6},
                {r:0,c:7},
                {r:0,c:8},{r:1,c:8},{r:2,c:8},{r:3,c:8},{r:4,c:8},{r:5,c:8},
                {r:6,c:9},{r:6,c:10},{r:6,c:11},{r:6,c:12},{r:6,c:13},{r:6,c:14},
                {r:7,c:14},
                {r:8,c:14},{r:8,c:13},{r:8,c:12},{r:8,c:11},{r:8,c:10},{r:8,c:9},
                {r:9,c:8},{r:10,c:8},{r:11,c:8},{r:12,c:8},{r:13,c:8},{r:14,c:8},
                {r:14,c:7},
                {r:14,c:6},{r:13,c:6},{r:12,c:6},{r:11,c:6},{r:10,c:6},{r:9,c:6},
                {r:8,c:5},{r:8,c:4},{r:8,c:3},{r:8,c:2},{r:8,c:1},{r:8,c:0},
                {r:7,c:0}
            ];

            const playerConfigs = {
                Red: { startIdx: 1, tokenClass: 'red-piece', slotPrefix: 'r-slot-' },
                Green: { startIdx: 14, tokenClass: 'green-piece', slotPrefix: 'g-slot-' },
                Yellow: { startIdx: 27, tokenClass: 'yellow-piece', slotPrefix: 'y-slot-' },
                Blue: { startIdx: 40, tokenClass: 'blue-piece', slotPrefix: 'b-slot-' }
            };

            const diceFaces = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅'];
            
            let players = ['Red', 'Green', 'Yellow', 'Blue'];
            let currentTurn = 0; let currentRoll = 0; let hasMoved = true;
            const tokensState = {};

            ['Red', 'Green', 'Yellow', 'Blue'].forEach(p => {
                tokensState[p] = [];
                for(let i=0; i<4; i++) {
                    const tokenEl = document.createElement('div');
                    tokenEl.classList.add('token', playerConfigs[p].tokenClass);
                    tokenEl.dataset.player = p; tokenEl.dataset.index = i;
                    tokensState[p].push({ el: tokenEl, pos: -1 });
                    document.getElementById(`${playerConfigs[p].slotPrefix}${i}`).appendChild(tokenEl);
                }
            });

            ['Red', 'Green', 'Yellow', 'Blue'].forEach((color) => {
                document.getElementById(`dice-${color}`).addEventListener("click", function() {
                    if (!hasMoved || players[currentTurn] !== color || isAnimating) return;
                    
                    if (boardPlayersIdentity[color].type === 'bot' && gameMode !== 'offline') return;

                    hasMoved = false; this.classList.add("rolling"); playDiceSound();
                    setTimeout(() => {
                        currentRoll = Math.floor(Math.random() * 6) + 1;
                        this.innerText = diceFaces[currentRoll - 1]; this.classList.remove("rolling");
                        
                        if (currentRoll === 6 && color === chosenHumanColor) {
                            matchSixesCount++;
                            if (matchSixesCount === 3) awardProgressXP(40);
                        }

                        const activePlayer = players[currentTurn]; let options = 0;
                        tokensState[activePlayer].forEach(token => {
                            if (token.pos === -1 && currentRoll === 6) { token.el.classList.add('playable'); options++; }
                            else if (token.pos >= 0 && token.pos + currentRoll <= 57) { token.el.classList.add('playable'); options++; }
                        });

                        if (options === 0) {
                            document.getElementById('live-alert-feed').innerText = `${boardPlayersIdentity[activePlayer].label} rolled ${currentRoll}. No path options.`;
                            setTimeout(switchTurn, 1000);
                        } else {
                            document.getElementById('live-alert-feed').innerText = `${boardPlayersIdentity[activePlayer].label} rolled ${currentRoll}! Move a piece.`;
                            if (boardPlayersIdentity[activePlayer].type === 'bot') {
                                setTimeout(executeSmartBotDecision, 800);
                            }
                        }
                    }, 400);
                });
            });

            document.addEventListener('click', (e) => {
                const tokenEl = e.target.closest('.token');
                if (!tokenEl || !tokenEl.classList.contains('playable') || isAnimating) return;
                
                const p = tokenEl.dataset.player;
                if (boardPlayersIdentity[p].type === 'bot' && gameMode !== 'offline') return;
                
                executeMove(tokensState[p][parseInt(tokenEl.dataset.index)]);
            });

            // --- Dynamic Lobby Entrance Trigger & Simulated Server Matchmaking ---
            document.getElementById('start-game-btn').addEventListener('click', () => {
                gameMode = document.getElementById('mode-select').value;
                entryFee = parseInt(document.getElementById('prize-select').value);

                if (!isAdmin) {
                    if (playerCoins < entryFee) return alert("❌ Insufficient coins balance for entry stakes!");
                    playerCoins -= entryFee;
                }

                if (gameMode === 'online') {
                    launchMatchmakingSimulation();
                } else {
                    initializeBoardGameStructure();
                }
            });

            function launchMatchmakingSimulation() {
                const mmOverlay = document.getElementById('matchmaking-screen');
                const slotsBox = document.getElementById('mm-slots-container');
                const statusTxt = document.getElementById('mm-status-text');
                const timerTxt = document.getElementById('mm-timer-announcer');

                mmOverlay.style.display = 'flex';
                slotsBox.innerHTML = "";

                for(let i = 0; i < chosenPlayerCount; i++) {
                    const slot = document.createElement('div');
                    slot.classList.add('mm-slot');
                    slot.id = `mm-slot-${i}`;
                    slot.innerText = (i === 0) ? (loggedInUser ? loggedInUser.toUpperCase() : "YOU") : "Searching...";
                    if(i === 0) slot.classList.add('filled');
                    slotsBox.appendChild(slot);
                }

                let elapsedSeconds = 0;
                statusTxt.innerText = "Querying regional player lobby server records...";
                
                const shuffledFakeUsers = [...fakeUsernamesPool].sort(() => 0.5 - Math.random());
                
                clearInterval(matchmakingTimerInterval);
                matchmakingTimerInterval = setInterval(() => {
                    elapsedSeconds++;
                    timerTxt.innerText = `Time elapsed: ${elapsedSeconds}s (Max wait: 6s)`;

                    if (elapsedSeconds === 2 && chosenPlayerCount > 1) {
                        fillMatchmakingSlot(1, shuffledFakeUsers[0]);
                    }
                    if (elapsedSeconds === 3 && chosenPlayerCount > 2) {
                        fillMatchmakingSlot(2, shuffledFakeUsers[1]);
                    }
                    if (elapsedSeconds === 4 && chosenPlayerCount > 3) {
                        fillMatchmakingSlot(3, shuffledFakeUsers[2]);
                    }

                    if (elapsedSeconds >= 5) {
                        clearInterval(matchmakingTimerInterval);
                        statusTxt.innerText = "Matchmaking complete! Loading game matrix floor...";
                        
                        setTimeout(() => {
                            mmOverlay.style.display = 'none';
                            initializeBoardGameStructure();
                        }, 800);
                    }
                }, 1000);
            }

            function fillMatchmakingSlot(index, simulatedName) {
                const slot = document.getElementById(`mm-slot-${index}`);
                if(slot && !slot.classList.contains('filled')) {
                    slot.innerText = simulatedName;
                    slot.classList.add('filled');
                    playSpecialSound();
                }
            }

            document.getElementById('mm-cancel-search').addEventListener('click', () => {
                clearInterval(matchmakingTimerInterval);
                document.getElementById('matchmaking-screen').style.display = 'none';
                if (!isAdmin) playerCoins += entryFee; 
                alert("Queue aborted safely. Stakes refunded.");
            });

            // --- Board Core Configurator Engine ---
            function initializeBoardGameStructure() {
                const allColors = ['Red', 'Green', 'Yellow', 'Blue'];
                
                const indexShift = allColors.indexOf(chosenHumanColor);
                const structuredColors = [];
                for(let i=0; i<4; i++) {
                    structuredColors.push(allColors[(indexShift + i) % 4]);
                }

                players = structuredColors.slice(0, chosenPlayerCount);

                allColors.forEach(c => {
                    const baseBox = document.getElementById(`base-${c}`);
                    const diceBox = document.getElementById(`dice-${c}`);
                    
                    if (players.includes(c)) {
                        baseBox.style.display = 'block';
                        baseBox.classList.add('active-player-base');
                        diceBox.style.display = 'flex';
                        
                        if (c === chosenHumanColor) {
                            boardPlayersIdentity[c] = { type: 'human', label: loggedInUser ? loggedInUser.toUpperCase() : 'YOU' };
                        } else {
                            if (gameMode === 'offline') {
                                boardPlayersIdentity[c] = { type: 'human', label: `Local ${c}` };
                            } else {
                                const targetSlotIndex = players.indexOf(c);
                                const slotNode = document.getElementById(`mm-slot-${targetSlotIndex}`);
                                
                                if (gameMode === 'online' && slotNode && slotNode.innerText !== "Searching...") {
                                    boardPlayersIdentity[c] = { type: 'bot', label: slotNode.innerText }; 
                                } else {
                                    boardPlayersIdentity[c] = { type: 'bot', label: `SmartBot_${c}` }; 
                                }
                            }
                        }
                    } else {
                        baseBox.style.display = 'block';
                        baseBox.classList.remove('active-player-base');
                        diceBox.style.display = 'none';
                        boardPlayersIdentity[c] = { type: 'none', label: 'Unused' };
                    }

                    document.getElementById(`lbl-${c}`).innerText = boardPlayersIdentity[c].label;
                });

                currentPool = entryFee * chosenPlayerCount;
                document.getElementById('current-pool-view').innerText = currentPool;

                allColors.forEach(col => {
                    playerBalances[col] = 1500;
                });

                document.getElementById('lobby').style.display = 'none';
                document.getElementById('game-frame').style.display = 'flex';
                
                currentTurn = 0;
                hasMoved = true;
                
                players.forEach(p => document.getElementById(`dice-${p}`).classList.remove('active-turn'));
                document.getElementById(`dice-${players[0]}`).classList.add('active-turn');
                
                document.getElementById('live-alert-feed').innerText = `Tournament match initialized! ${boardPlayersIdentity[players[0]].label}'s turn.`;

                syncCoinDisplays();
                updateAdminLiveMonitor();

                if (boardPlayersIdentity[players[0]].type === 'bot') {
                    setTimeout(() => { triggerBotAutoRoll(players[0]); }, 1000);
                }
            }

            // --- Bot Mechanical Trigger System ---
            function triggerBotAutoRoll(activeColor) {
                if (isAnimating || hasMoved === false) return;
                
                const dNode = document.getElementById(`dice-${activeColor}`);
                if (!dNode) return;

                hasMoved = false;
                dNode.classList.add("rolling");
                playDiceSound();

                setTimeout(() => {
                    currentRoll = Math.floor(Math.random() * 6) + 1;
                    dNode.innerText = diceFaces[currentRoll - 1];
                    dNode.classList.remove("rolling");

                    let options = 0;
                    tokensState[activeColor].forEach(token => {
                        if (token.pos === -1 && currentRoll === 6) { token.el.classList.add('playable'); options++; }
                        else if (token.pos >= 0 && token.pos + currentRoll <= 57) { token.el.classList.add('playable'); options++; }
                    });

                    if (options === 0) {
                        document.getElementById('live-alert-feed').innerText = `${boardPlayersIdentity[activeColor].label} rolled ${currentRoll}. No path options.`;
                        setTimeout(switchTurn, 1000);
                    } else {
                        document.getElementById('live-alert-feed').innerText = `${boardPlayersIdentity[activeColor].label} rolled ${currentRoll}! Calculating step path...`;
                        setTimeout(executeSmartBotDecision, 1000);
                    }
                }, 1000);
            }

            // --- Strategic Engine Calculations ---
            function executeSmartBotDecision() {
                const activePlayer = players[currentTurn];
                const validTokens = tokensState[activePlayer].filter(t => t.el.classList.contains('playable'));
                
                if (validTokens.length === 0) { switchTurn(); return; }

                let bestToken = validTokens[0];
                let highestScore = -9999;

                validTokens.forEach(token => {
                    let score = 0;

                    if (token.pos >= 0 && token.pos + currentRoll < 51) {
                        let potentialGlobalIdx = (playerConfigs[activePlayer].startIdx + token.pos + currentRoll) % 52;
                        let targetCell = cellsMatrix[globalPath[potentialGlobalIdx].r][globalPath[potentialGlobalIdx].c];
                        
                        if (targetCell && !targetCell.classList.contains('star-safe')) {
                            players.forEach(enemy => {
                                if (enemy !== activePlayer) {
                                    tokensState[enemy].forEach(et => {
                                        if (et.pos >= 0 && et.pos < 51) {
                                            let enemyGlobalIdx = (playerConfigs[enemy].startIdx + et.pos) % 52;
                                            if (potentialGlobalIdx === enemyGlobalIdx) score += 1000; 
                                        }
                                    });
                                }
                            });
                        }
                    }

                    if (token.pos + currentRoll === 57) score += 800; 
                    if (token.pos === -1 && currentRoll === 6) score += 500; 
                    score += token.pos * 2;

                    if (score > highestScore) {
                        highestScore = score; bestToken = token;
                    }
                });

                executeBotMove(bestToken);
            }

            async function executeBotMove(token) {
                isAnimating = true; 
                const p = token.el.dataset.player; 
                clearPlayableAnimations();

                if (token.pos === -1 && currentRoll === 6) {
                    token.pos = 0; 
                    playMoveSound(); 
                    renderTokenPosition(p, token.pos, token.el);
                } else if (token.pos >= 0) {
                    const destination = token.pos + currentRoll;
                    while (token.pos < destination) {
                        token.pos++; 
                        playMoveSound(); 
                        renderTokenPosition(p, token.pos, token.el);
                        await new Promise(r => setTimeout(r, 120));
                    }
                }
                
                const captured = checkCaptures(p, token);
                updateGoalTrianglesScoreboard();
                
                if(checkVictoryCondition(p)) {
                    triggerVictoryWindow(p);
                    isAnimating = false; 
                    return;
                }

                isAnimating = false;
                
                if (currentRoll === 6 || captured) {
                    document.getElementById('live-alert-feed').innerText = `${boardPlayersIdentity[p].label} earned a bonus roll sequence!`;
                    hasMoved = true;
                    setTimeout(() => { triggerBotAutoRoll(p); }, 1000);
                } else { 
                    switchTurn(); 
                }
            }

            async function executeMove(token) {
                isAnimating = true; const p = token.el.dataset.player; clearPlayableAnimations();
                if (token.pos === -1 && currentRoll === 6) {
                    token.pos = 0; playMoveSound(); renderTokenPosition(p, token.pos, token.el);
                } else if (token.pos >= 0) {
                    const destination = token.pos + currentRoll;
                    while (token.pos < destination) {
                        token.pos++; playMoveSound(); renderTokenPosition(p, token.pos, token.el);
                        await new Promise(r => setTimeout(r, 120));
                    }
                }
                
                const captured = checkCaptures(p, token);
                updateGoalTrianglesScoreboard();
                
                if(checkVictoryCondition(p)) {
                    triggerVictoryWindow(p);
                    isAnimating = false; return;
                }

                isAnimating = false;
                
                if (currentRoll === 6 || captured) {
                    document.getElementById('live-alert-feed').innerText = `${boardPlayersIdentity[p].label} earned a bonus roll sequence!`;
                    hasMoved = true;
                } else { switchTurn(); }
            }

            function renderTokenPosition(player, currentStepPos, tokenElement) {
                if (currentStepPos === -1) return;
                const config = playerConfigs[player]; let cell;
                
                if (currentStepPos < 51) {
                    let pathIdx = (config.startIdx + currentStepPos) % 52;
                    cell = cellsMatrix[globalPath[pathIdx].r][globalPath[pathIdx].c];
                } else if (currentStepPos >= 51 && currentStepPos < 57) {
                    let stepsIn = currentStepPos - 51;
                    if(player === 'Red') cell = cellsMatrix[7][1 + stepsIn];
                    if(player === 'Green') cell = cellsMatrix[1 + stepsIn][7];
                    if(player === 'Yellow') cell = cellsMatrix[7][13 - stepsIn];
                    if(player === 'Blue') cell = cellsMatrix[13 - stepsIn][7];
                } else {
                    tokenElement.remove();
                    if (player === chosenHumanColor) awardProgressXP(15);
                    return;
                }
                if (cell) cell.appendChild(tokenElement);
            }

            function checkCaptures(movingPlayer, movingToken) {
                if (movingToken.pos >= 51) return false;
                let movingGlobalIdx = (playerConfigs[movingPlayer].startIdx + movingToken.pos) % 52;
                let destCell = cellsMatrix[globalPath[movingGlobalIdx].r][globalPath[movingGlobalIdx].c];

                if (destCell && destCell.classList.contains('star-safe')) return false;
                let captured = false;

                players.forEach(enemy => {
                    if (enemy === movingPlayer) return;
                    tokensState[enemy].forEach((et, enemyIdx) => {
                        if (et.pos === -1 || et.pos >= 51) return;
                        let enemyGlobalIdx = (playerConfigs[enemy].startIdx + et.pos) % 52;
                        if (movingGlobalIdx === enemyGlobalIdx) {
                            et.pos = -1; document.getElementById(`${playerConfigs[enemy].slotPrefix}${enemyIdx}`).appendChild(et.el);
                            document.getElementById('live-alert-feed').innerText = `💥 ${boardPlayersIdentity[movingPlayer].label} captured ${boardPlayersIdentity[enemy].label}!`;
                            playCaptureSound(); captured = true;

                            if (movingPlayer === chosenHumanColor && !matchKillAchieved) {
                                matchKillAchieved = true; awardProgressXP(60);
                            }
                        }
                    });
                });
                return captured;
            }

            function updateGoalTrianglesScoreboard() {
                ['Red', 'Green', 'Yellow', 'Blue'].forEach(p => {
                    let homeCount = tokensState[p].filter(t => t.pos === 57).length;
                    document.getElementById(`score-${p}`).innerText = `${homeCount}/4`;
                });
            }

            function checkVictoryCondition(player) {
                return tokensState[player].every(t => t.pos === 57);
            }

            function triggerVictoryWindow(winner) {
                playSpecialSound();
                document.getElementById('victory-title').innerText = `${boardPlayersIdentity[winner].label} Wins!`;
                
                if (winner === chosenHumanColor) {
                    if (!isAdmin) playerCoins += currentPool;
                    document.getElementById('victory-desc').innerText = `Congratulations! You conquered the arena floor and secured the entire prize pool stake of 🪙 ${currentPool} Coins!\n\nEarned bonus +80 Battle Pass progress XP!`;
                    awardProgressXP(80);
                } else {
                    document.getElementById('victory-desc').innerText = `Match Concluded. ${boardPlayersIdentity[winner].label} claimed the final step victory. The prize stake has been forfeited.`;
                }
                document.getElementById('victory-screen').style.display = 'flex';
                syncCoinDisplays();
            }

            document.getElementById('victory-payout-btn').addEventListener('click', () => {
                document.getElementById('victory-screen').style.display = 'none';
                document.getElementById('game-frame').style.display = 'none';
                document.getElementById('lobby').style.display = 'block';
                
                ['Red', 'Green', 'Yellow', 'Blue'].forEach(p => {
                    tokensState[p].forEach((token, idx) => {
                        token.pos = -1;
                        const defaultHolder = document.getElementById(`${playerConfigs[p].slotPrefix}${idx}`);
                        if (defaultHolder) {
                            defaultHolder.innerHTML = "";
                            defaultHolder.appendChild(token.el);
                        }
                    });
                    const dNode = document.getElementById(`dice-${p}`);
                    if (dNode) {
                        dNode.innerText = '⚀';
                        dNode.classList.remove("active-turn");
                    }
                });
                
                matchSixesCount = 0; matchKillAchieved = false;
                updateGoalTrianglesScoreboard();
                syncCoinDisplays();
                updateAdminLiveMonitor();
            });

            function clearPlayableAnimations() { document.querySelectorAll('.token').forEach(el => el.classList.remove('playable')); }

            function switchTurn() {
                clearPlayableAnimations();
                document.getElementById(`dice-${players[currentTurn]}`).classList.remove("active-turn");
                currentTurn = (currentTurn + 1) % players.length;
                const nextPlayer = players[currentTurn];
                document.getElementById(`dice-${nextPlayer}`).classList.add("active-turn");
                document.getElementById('live-alert-feed').innerText = `Turn shifted to ${boardPlayersIdentity[nextPlayer].label}.`;
                hasMoved = true;

                if (boardPlayersIdentity[nextPlayer].type === 'bot') {
                    setTimeout(() => { triggerBotAutoRoll(nextPlayer); }, 1200);
                }
            }

            syncCoinDisplays();
        });
    </script>
</body>
</html>
