<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
            <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
        <meta name="mobile-web-app-capable" content="yes">
        <meta name="apple-mobile-web-app-capable" content="yes">
        <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
        <meta name="theme-color" content="#667eea">
        <link rel="manifest" href="data:application/json;base64,ewogICJuYW1lIjogIk1lYWwgVHJhY2tlciBQcm8iLAogICJzaG9ydF9uYW1lIjogIk1lYWwgVHJhY2tlciIsCiAgImRlc2NyaXB0aW9uIjogIlRyYWNrIHlvdXIgZGFpbHkgbWVhbHMgYW5kIGdldCByZW1pbmRlcnMiLAogICJzdGFydF91cmwiOiAiLiIsCiAgImRpc3BsYXkiOiAic3RhbmRhbG9uZSIsCiAgImJhY2tncm91bmRfY29sb3IiOiAiIzY2N2VlYSIsCiAgInRoZW1lX2NvbG9yIjogIiM2NjdlZWEiLAogICJpY29ucyI6IFsKICAgIHsKICAgICAgInNyYyI6ICJkYXRhOmltYWdlL3N2Zyt4bWw7YmFzZTY0LFBITjJaeUIzYVdSMGFEMGlNVEk0SWlCb1pXbG5hSFE5SWpFeU9DSWdkbWxsZDBKdmVEMGlNQ0F3SURFeU9DQXhNamhpSUhocGJHNXpQU0pvZEhSd09pOHZkM2QzTG5jekxtOXlaeTh5TURBd0wzTjJaeUkrUEdKaFkydG5jbTkxYm1RZ1ptbHNiRDBpSTJZM05qUmlZVElpTHo0OGNHRjBhQ0JrUFNKdE5qUWdNamd1Tmprc05qTWdNelV1TnpVdE1URWdORFl1TXpZdE1USWdOVE11T1MwdU9TNDBNeUE0TGpodE1UQXVOVFlnTVRBdU1USjJMaTQ0TFM0MU1qVm9MVGNnTFRFdWVpSWdabWxzYkQwaWFGaHdiR0Y1T2lNeE5XTTFZekF4SUdsc2JHMXNJR2w0S0dOdmJuTnBaR1Z5TDBkNmFISWxhQ05tWnpCMFl6TTRNR0ZsS1NJdlBqeDJhV1JsYnlCM2FXUjBhRDBpTXpJaUlHaGxhV2RvZEQwaU16SWlJSE5wZEQwaGNISmxjMlZ5ZG1WQmMzQmxZM1JTWVhScGJ5SStQR0ZzYVhwcGJuQmhkR2dnWm05eWJUMGlZMmx5WTJ4bElpQnllRDBpTWlJdlBqeHdZWFJvSUhOMGNtOXJaVDBpSXpjM01tWXlaaUlnYzNSeWIydGxMWGRwWkhSb1BTSTJJaUJtYVd4c1BTSWpZemxtWm1abUlpQmtQU0p0TlRRdU5UTWdNUzR3TW5NeE9TNDBNelF1TlRrNE1qTWdNVEl1TVNCekxUVXVOREUwTFRFeExqUTNNU0EzTGpFeE0yMDNJR3d1TVRjNUxUSXVNVGcwTFM0MU56Umg0VkEwSUFCaFp3QWdBRzl3Z0FDb0FLMEFxUUNqQUtVQW53VFFBSHRJZ0FBZ0FHQ1l0QXhjbUxRQVRBQTB2QVKWQUE2UUFEa1lteWY1a1lOT1U2czR2SkJBQTBBRHNJU0FCWUFDUXhQWEpVWW9BZkFBa0FBeUVHZ0FKbzlnUm9BTXowK1JxSTcyK2lRVjRBSndBUmNocWdBQUFBQUFBQUFRQUF4aXRBQUFBaUQwPVwpaUlITnBiVzVwZVdRaUlDQWtMWE5CUUVvUVFsbUFZUVFBRUFBZ0FnIiwKICAgICAgInNpemVzIjogIjEyOHgxMjgiLAogICAgICAidHlwZSI6ICJpbWFnZS9zdmcreG1sIgogICAgfQogIF0KfQ==">
    <title>Meal Tracker Pro</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 400px;
            margin: 0 auto;
            background: white;
            min-height: 100vh;
            box-shadow: 0 0 30px rgba(0,0,0,0.2);
        }

        .header {
            background: linear-gradient(135deg, #ff6b6b, #ee5a24);
            color: white;
            padding: 20px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header h1 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        .date-selector {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            margin-top: 10px;
        }

        .date-nav {
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            padding: 8px 12px;
            border-radius: 50%;
            cursor: pointer;
            transition: all 0.3s;
        }

        .date-nav:hover {
            background: rgba(255,255,255,0.3);
            transform: scale(1.1);
        }

        .current-date {
            font-weight: bold;
            font-size: 16px;
        }

        .nav-tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 2px solid #e9ecef;
        }

        .nav-tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            background: none;
            border: none;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            border-bottom: 3px solid transparent;
        }

        .nav-tab.active {
            background: white;
            color: #667eea;
            border-bottom-color: #667eea;
        }

        .tab-content {
            display: none;
            padding: 20px;
        }

        .tab-content.active {
            display: block;
        }

        .meal-section {
            background: white;
            border-radius: 15px;
            margin-bottom: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .meal-header {
            padding: 15px 20px;
            font-weight: bold;
            color: white;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .breakfast { background: linear-gradient(135deg, #ffeaa7, #fdcb6e); }
        .lunch { background: linear-gradient(135deg, #74b9ff, #0984e3); }
        .dinner { background: linear-gradient(135deg, #fd79a8, #e84393); }

        .meal-content {
            padding: 20px;
        }

        .meal-input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e9ecef;
            border-radius: 8px;
            margin-bottom: 10px;
            font-size: 14px;
            transition: border-color 0.3s;
        }

        .meal-input:focus {
            outline: none;
            border-color: #667eea;
        }

        .meal-checkbox {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 15px;
            padding: 10px;
            background: #f8f9fa;
            border-radius: 8px;
        }

        .meal-checkbox input[type="checkbox"] {
            width: 20px;
            height: 20px;
            cursor: pointer;
        }

        .notification-time {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 10px;
        }

        .notification-time input[type="time"] {
            padding: 8px;
            border: 2px solid #e9ecef;
            border-radius: 6px;
            font-size: 14px;
        }

        .btn {
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            width: 100%;
            margin-bottom: 10px;
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .btn-success {
            background: linear-gradient(135deg, #00b894, #00a085);
            color: white;
        }

        .btn-danger {
            background: linear-gradient(135deg, #e17055, #d63031);
            color: white;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .stat-number {
            font-size: 28px;
            font-weight: bold;
            color: #667eea;
        }

        .stat-label {
            font-size: 12px;
            color: #666;
            margin-top: 5px;
        }

        .history-item {
            background: white;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .history-date {
            font-weight: bold;
            color: #667eea;
            margin-bottom: 10px;
        }

        .history-meals {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
        }

        .history-meal {
            text-align: center;
            padding: 8px;
            border-radius: 6px;
            font-size: 12px;
        }

        .meal-completed {
            background: #d4edda;
            color: #155724;
        }

        .meal-missed {
            background: #f8d7da;
            color: #721c24;
        }

        .settings-item {
            background: white;
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 15px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .settings-label {
            font-weight: 500;
            margin-bottom: 10px;
            color: #333;
        }

        .toggle {
            position: relative;
            width: 60px;
            height: 30px;
            background: #ccc;
            border-radius: 15px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .toggle.active {
            background: #667eea;
        }

        .toggle::after {
            content: '';
            position: absolute;
            width: 26px;
            height: 26px;
            background: white;
            border-radius: 50%;
            top: 2px;
            left: 2px;
            transition: left 0.3s;
        }

        .toggle.active::after {
            left: 32px;
        }

        .install-prompt {
            position: fixed;
            bottom: 20px;
            left: 20px;
            right: 20px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 15px 20px;
            border-radius: 12px;
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.3s ease;
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .install-prompt.show {
            transform: translateY(0);
            opacity: 1;
        }

        .install-prompt .install-text {
            flex: 1;
            margin-right: 15px;
        }

        .install-prompt .install-buttons {
            display: flex;
            gap: 10px;
        }

        .install-btn {
            background: rgba(255, 255, 255, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.3);
            color: white;
            padding: 8px 16px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.2s;
        }

        .install-btn:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .pwa-status {
            position: fixed;
            top: 10px;
            left: 50%;
            transform: translateX(-50%);
            background: #28a745;
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 12px;
            opacity: 0;
            transition: opacity 0.3s;
            z-index: 1001;
        }

        .pwa-status.show {
            opacity: 1;
        }

        @media (max-width: 480px) {
            .container {
                max-width: 100%;
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header class="header">
            <h1>🍽️ Meal Tracker Pro</h1>
            <div class="date-selector">
                <button class="date-nav" onclick="changeDate(-1)">◀</button>
                <span class="current-date" id="currentDate"></span>
                <button class="date-nav" onclick="changeDate(1)">▶</button>
            </div>
        </header>

        <nav class="nav-tabs">
            <button class="nav-tab active" onclick="switchTab('today')">Today</button>
            <button class="nav-tab" onclick="switchTab('history')">History</button>
            <button class="nav-tab" onclick="switchTab('settings')">Settings</button>
        </nav>

        <!-- Today Tab -->
        <div id="today" class="tab-content active">
            <div class="meal-section">
                <div class="meal-header breakfast">
                    <span>🌅 Breakfast</span>
                    <span id="breakfastTime">08:00</span>
                </div>
                <div class="meal-content">
                    <input type="text" class="meal-input" id="breakfastMenu" placeholder="Enter breakfast menu...">
                    <div class="notification-time">
                        <span>Remind at:</span>
                        <input type="time" id="breakfastNotif" value="08:00" onchange="updateMealTime('breakfast', this.value)">
                    </div>
                    <div class="meal-checkbox">
                        <input type="checkbox" id="breakfastCheck" onchange="updateMealStatus('breakfast', this.checked)">
                        <label for="breakfastCheck">Completed</label>
                    </div>
                </div>
            </div>

            <div class="meal-section">
                <div class="meal-header lunch">
                    <span>☀️ Lunch</span>
                    <span id="lunchTime">13:00</span>
                </div>
                <div class="meal-content">
                    <input type="text" class="meal-input" id="lunchMenu" placeholder="Enter lunch menu...">
                    <div class="notification-time">
                        <span>Remind at:</span>
                        <input type="time" id="lunchNotif" value="13:00" onchange="updateMealTime('lunch', this.value)">
                    </div>
                    <div class="meal-checkbox">
                        <input type="checkbox" id="lunchCheck" onchange="updateMealStatus('lunch', this.checked)">
                        <label for="lunchCheck">Completed</label>
                    </div>
                </div>
            </div>

            <div class="meal-section">
                <div class="meal-header dinner">
                    <span>🌙 Dinner</span>
                    <span id="dinnerTime">20:00</span>
                </div>
                <div class="meal-content">
                    <input type="text" class="meal-input" id="dinnerMenu" placeholder="Enter dinner menu...">
                    <div class="notification-time">
                        <span>Remind at:</span>
                        <input type="time" id="dinnerNotif" value="20:00" onchange="updateMealTime('dinner', this.value)">
                    </div>
                    <div class="meal-checkbox">
                        <input type="checkbox" id="dinnerCheck" onchange="updateMealStatus('dinner', this.checked)">
                        <label for="dinnerCheck">Completed</label>
                    </div>
                </div>
            </div>

            <button class="btn btn-primary" onclick="saveMealPlan()">💾 Save Today's Plan</button>
        </div>

        <!-- History Tab -->
        <div id="history" class="tab-content">
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-number" id="weeklyStreak">0</div>
                    <div class="stat-label">Week Streak</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="monthlyMeals">0</div>
                    <div class="stat-label">Monthly Meals</div>
                </div>
            </div>
            
            <button class="btn btn-success" onclick="generatePDFReport()">📊 Download PDF Report</button>
            <button class="btn btn-danger" onclick="clearAllData()">🗑️ Clear All Data</button>
            
            <div id="historyList"></div>
        </div>

        <!-- Settings Tab -->
        <div id="settings" class="tab-content">
            <div class="settings-item">
                <div class="settings-label">🔔 Push Notifications</div>
                <div class="toggle" id="notificationToggle" onclick="toggleNotifications()"></div>
            </div>
            
            <div class="settings-item">
                <div class="settings-label">🌙 Dark Mode</div>
                <div class="toggle" id="darkModeToggle" onclick="toggleDarkMode()"></div>
            </div>
            
            <div class="settings-item">
                <div class="settings-label">📱 App Version</div>
                <div>Meal Tracker Pro v1.0</div>
            </div>
        </div>

        <!-- Install Prompt -->
        <div id="installPrompt" class="install-prompt">
            <div class="install-text">
                <strong>📱 Install Meal Tracker</strong><br>
                <small>Add to home screen for easy access!</small>
            </div>
            <div class="install-buttons">
                <button class="install-btn" onclick="installPWA()">Install</button>
                <button class="install-btn" onclick="dismissInstallPrompt()">Later</button>
            </div>
        </div>

        <!-- PWA Status -->
        <div id="pwaStatus" class="pwa-status"></div>

        <!-- Notification -->
        <div id="notification" class="notification"></div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script>
        let currentDate = new Date();
        let mealData = {};
        let notificationsEnabled = true;
        let deferredPrompt;
        let isInstalled = false;

        // PWA Manifest
        const manifest = {
            "name": "Meal Tracker Pro",
            "short_name": "Meal Tracker",
            "description": "Track your daily meals and get reminders",
            "start_url": "./",
            "display": "standalone",
            "background_color": "#667eea",
            "theme_color": "#667eea",
            "orientation": "portrait",
            "icons": [
                {
                    "src": "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTkyIiBoZWlnaHQ9IjE5MiIgdmlld0JveD0iMCAwIDEyOCAxMjgiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJiZyIgeDE9IjAiIHkxPSIwIiB4Mj0iMSIgeTI9IjEiPjxzdG9wIG9mZnNldD0iMCIgc3RvcC1jb2xvcj0iIzY2N2VlYSIvPjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzc2NGJhMiIvPjwvbGluZWFyR3JhZGllbnQ+PC9kZWZzPjxyZWN0IHdpZHRoPSIxMjgiIGhlaWdodD0iMTI4IiBmaWxsPSJ1cmwoI2JnKSIvPjx0ZXh0IHg9IjY0IiB5PSI4MCIgZm9udC1zaXplPSI1NiIgZmlsbD0iI2ZmZmZmZiIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9InNhbnMtc2VyaWYiPvCfjaU8L3RleHQ+PC9zdmc+",
                    "sizes": "192x192",
                    "type": "image/svg+xml",
                    "purpose": "any maskable"
                },
                {
                    "src": "data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNTEyIiBoZWlnaHQ9IjUxMiIgdmlld0JveD0iMCAwIDEyOCAxMjgiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGRlZnM+PGxpbmVhckdyYWRpZW50IGlkPSJiZyIgeDE9IjAiIHkxPSIwIiB4Mj0iMSIgeTI9IjEiPjxzdG9wIG9mZnNldD0iMCIgc3RvcC1jb2xvcj0iIzY2N2VlYSIvPjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzc2NGJhMiIvPjwvbGluZWFyR3JhZGllbnQ+PC9kZWZzPjxyZWN0IHdpZHRoPSIxMjgiIGhlaWdodD0iMTI4IiBmaWxsPSJ1cmwoI2JnKSIvPjx0ZXh0IHg9IjY0IiB5PSI4MCIgZm9udC1zaXplPSI1NiIgZmlsbD0iI2ZmZmZmZiIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1mYW1pbHk9InNhbnMtc2VyaWYiPvCfjaU8L3RleHQ+PC9zdmc+",
                    "sizes": "512x512",
                    "type": "image/svg+xml"
                }
            ]
        };

        // Create and inject manifest
        const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
        const manifestURL = URL.createObjectURL(manifestBlob);
        document.getElementById('manifest-placeholder').href = manifestURL;

        // Initialize app
        document.ad
