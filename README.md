# ridz-dwonloader
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ridz Downloader - Download Video TikTok Gratis</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
        
        * {
            font-family: 'Poppins', sans-serif;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .glass-effect {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .floating {
            animation: floating 3s ease-in-out infinite;
        }
        
        @keyframes floating {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        
        .pulse-glow {
            animation: pulse-glow 2s infinite;
        }
        
        @keyframes pulse-glow {
            0%, 100% { box-shadow: 0 0 20px rgba(102, 126, 234, 0.5); }
            50% { box-shadow: 0 0 30px rgba(102, 126, 234, 0.8); }
        }
        
        .slide-in {
            animation: slideIn 0.5s ease-out;
        }
        
        @keyframes slideIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .progress-bar {
            width: 0%;
            transition: width 0.3s ease;
        }
        
        .tiktok-icon {
            background: linear-gradient(45deg, #ff0050, #00f2ea);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
    </style>
</head>
<body class="gradient-bg min-h-screen">
    <!-- Header -->
    <header class="glass-effect">
        <nav class="container mx-auto px-6 py-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 bg-white rounded-full flex items-center justify-center">
                        <i class="fas fa-download text-purple-600 text-xl"></i>
                    </div>
                    <h1 class="text-2xl font-bold text-white">Ridz Downloader</h1>
                </div>
                <div class="hidden md:flex items-center space-x-6">
                    <a href="#home" class="text-white hover:text-purple-200 transition-colors">Beranda</a>
                    <a href="#features" class="text-white hover:text-purple-200 transition-colors">Fitur</a>
                    <a href="#about" class="text-white hover:text-purple-200 transition-colors">Tentang</a>
                    <button class="bg-white text-purple-600 px-4 py-2 rounded-full font-semibold hover:bg-purple-100 transition-colors">
                        Premium
                    </button>
                </div>
                <button class="md:hidden text-white text-xl">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <main class="container mx-auto px-6 py-12">
        <div class="text-center mb-12">
            <div class="floating mb-8">
                <i class="fab fa-tiktok text-8xl tiktok-icon"></i>
            </div>
            <h2 class="text-5xl font-bold text-white mb-4">
                Download Video TikTok
                <span class="block text-purple-200">Tanpa Watermark</span>
            </h2>
            <p class="text-xl text-purple-100 mb-8 max-w-2xl mx-auto">
                Unduh video TikTok favorit Anda dengan kualitas HD, cepat, gratis, dan tanpa watermark. 
                Cukup paste link dan download!
            </p>
        </div>

        <!-- Download Form -->
        <div class="max-w-4xl mx-auto">
            <div class="glass-effect rounded-2xl p-8 mb-8 slide-in">
                <div class="flex flex-col md:flex-row gap-4 mb-6">
                    <div class="flex-1">
                        <input 
                            type="url" 
                            id="videoUrl"
                            placeholder="Paste link video TikTok di sini... (contoh: https://www.tiktok.com/@username/video/123456789)"
                            class="w-full px-6 py-4 rounded-xl border-2 border-purple-300 focus:border-purple-500 focus:outline-none text-gray-700 text-lg"
                        >
                    </div>
                    <button 
                        onclick="downloadVideo()"
                        class="bg-gradient-to-r from-purple-500 to-pink-500 text-white px-8 py-4 rounded-xl font-semibold text-lg hover:from-purple-600 hover:to-pink-600 transition-all pulse-glow"
                    >
                        <i class="fas fa-download mr-2"></i>
                        Download
                    </button>
                </div>
                
                <!-- Progress Bar -->
                <div id="progressContainer" class="hidden mb-6">
                    <div class="bg-gray-200 rounded-full h-3 mb-2">
                        <div id="progressBar" class="progress-bar bg-gradient-to-r from-purple-500 to-pink-500 h-3 rounded-full"></div>
                    </div>
                    <p id="progressText" class="text-white text-center">Memproses video...</p>
                </div>

                <!-- Video Preview -->
                <div id="videoPreview" class="hidden">
                    <div class="bg-white rounded-xl p-6">
                        <div class="flex flex-col md:flex-row gap-6">
                            <div class="md:w-1/3">
                                <div class="bg-gray-200 rounded-lg aspect-[9/16] flex items-center justify-center">
                                    <i class="fas fa-play-circle text-6xl text-gray-400"></i>
                                </div>
                            </div>
                            <div class="md:w-2/3">
                                <h3 class="text-xl font-bold text-gray-800 mb-2">Video TikTok Ditemukan!</h3>
                                <p class="text-gray-600 mb-4">@username - Video keren dari TikTok</p>
                                <div class="space-y-3">
                                    <button class="w-full bg-green-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-green-600 transition-colors">
                                        <i class="fas fa-download mr-2"></i>
                                        Download HD (Tanpa Watermark)
                                    </button>
                                    <button class="w-full bg-blue-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-blue-600 transition-colors">
                                        <i class="fas fa-music mr-2"></i>
                                        Download Audio MP3
                                    </button>
                                    <button class="w-full bg-purple-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-purple-600 transition-colors">
                                        <i class="fas fa-image mr-2"></i>
                                        Download Thumbnail
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Backend Setup Instructions -->
                <div id="backendInstructions" class="bg-gray-800 rounded-xl p-6 mt-6">
                    <h3 class="text-xl font-bold text-white mb-4">
                        <i class="fas fa-server mr-2"></i>
                        Backend Setup untuk Hosting
                    </h3>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="bg-green-600 rounded-lg p-4">
                            <h4 class="font-bold text-white mb-2">
                                <i class="fab fa-node-js mr-2"></i>
                                Node.js Backend
                            </h4>
                            <p class="text-green-100 text-sm">Express.js + TikTok API</p>
                        </div>
                        <div class="bg-blue-600 rounded-lg p-4">
                            <h4 class="font-bold text-white mb-2">
                                <i class="fab fa-python mr-2"></i>
                                Python Backend
                            </h4>
                            <p class="text-blue-100 text-sm">Flask/Django + yt-dlp</p>
                        </div>
                        <div class="bg-purple-600 rounded-lg p-4">
                            <h4 class="font-bold text-white mb-2">
                                <i class="fab fa-php mr-2"></i>
                                PHP Backend
                            </h4>
                            <p class="text-purple-100 text-sm">Laravel + cURL API</p>
                        </div>
                    </div>
                    <button onclick="showBackendCode()" class="mt-4 bg-yellow-500 text-black px-6 py-2 rounded-lg font-semibold hover:bg-yellow-400 transition-colors">
                        <i class="fas fa-code mr-2"></i>
                        Lihat Kode Backend
                    </button>
                </div>
            </div>

            <!-- Stats -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                <div class="glass-effect rounded-xl p-6 text-center">
                    <div class="text-3xl font-bold text-white mb-2" id="downloadCount">1,234,567</div>
                    <div class="text-purple-200">Video Diunduh</div>
                </div>
                <div class="glass-effect rounded-xl p-6 text-center">
                    <div class="text-3xl font-bold text-white mb-2">100%</div>
                    <div class="text-purple-200">Gratis Selamanya</div>
                </div>
                <div class="glass-effect rounded-xl p-6 text-center">
                    <div class="text-3xl font-bold text-white mb-2">⚡</div>
                    <div class="text-purple-200">Super Cepat</div>
                </div>
            </div>
        </div>

        <!-- Features Section -->
        <section id="features" class="mb-16">
            <h3 class="text-3xl font-bold text-white text-center mb-12">Fitur Unggulan</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="glass-effect rounded-xl p-6 text-center hover:scale-105 transition-transform">
                    <i class="fas fa-hd-video text-4xl text-purple-300 mb-4"></i>
                    <h4 class="text-xl font-semibold text-white mb-2">Kualitas HD</h4>
                    <p class="text-purple-200">Download video dengan kualitas terbaik hingga 1080p</p>
                </div>
                <div class="glass-effect rounded-xl p-6 text-center hover:scale-105 transition-transform">
                    <i class="fas fa-ban text-4xl text-purple-300 mb-4"></i>
                    <h4 class="text-xl font-semibold text-white mb-2">Tanpa Watermark</h4>
                    <p class="text-purple-200">Video bersih tanpa logo atau watermark TikTok</p>
                </div>
                <div class="glass-effect rounded-xl p-6 text-center hover:scale-105 transition-transform">
                    <i class="fas fa-bolt text-4xl text-purple-300 mb-4"></i>
                    <h4 class="text-xl font-semibold text-white mb-2">Super Cepat</h4>
                    <p class="text-purple-200">Proses download dalam hitungan detik</p>
                </div>
                <div class="glass-effect rounded-xl p-6 text-center hover:scale-105 transition-transform">
                    <i class="fas fa-mobile-alt text-4xl text-purple-300 mb-4"></i>
                    <h4 class="text-xl font-semibold text-white mb-2">Mobile Friendly</h4>
                    <p class="text-purple-200">Bekerja sempurna di semua perangkat</p>
                </div>
            </div>
        </section>

        <!-- How to Use -->
        <section class="mb-16">
            <h3 class="text-3xl font-bold text-white text-center mb-12">Cara Menggunakan</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="text-center">
                    <div class="w-16 h-16 bg-purple-500 rounded-full flex items-center justify-center mx-auto mb-4">
                        <span class="text-2xl font-bold text-white">1</span>
                    </div>
                    <h4 class="text-xl font-semibold text-white mb-2">Copy Link</h4>
                    <p class="text-purple-200">Salin link video TikTok yang ingin diunduh</p>
                </div>
                <div class="text-center">
                    <div class="w-16 h-16 bg-purple-500 rounded-full flex items-center justify-center mx-auto mb-4">
                        <span class="text-2xl font-bold text-white">2</span>
                    </div>
                    <h4 class="text-xl font-semibold text-white mb-2">Paste & Download</h4>
                    <p class="text-purple-200">Tempel link di kolom dan klik tombol download</p>
                </div>
                <div class="text-center">
                    <div class="w-16 h-16 bg-purple-500 rounded-full flex items-center justify-center mx-auto mb-4">
                        <span class="text-2xl font-bold text-white">3</span>
                    </div>
                    <h4 class="text-xl font-semibold text-white mb-2">Selesai!</h4>
                    <p class="text-purple-200">Video akan otomatis terunduh ke perangkat Anda</p>
                </div>
            </div>
        </section>
    </main>

    <!-- Backend Code Modal -->
    <div id="backendModal" class="fixed inset-0 bg-black bg-opacity-50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-xl max-w-6xl w-full max-h-[90vh] overflow-y-auto">
            <div class="p-6">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-gray-800">
                        <i class="fas fa-code mr-2"></i>
                        Kode Backend untuk Hosting
                    </h2>
                    <button onclick="closeBackendModal()" class="text-gray-500 hover:text-gray-700">
                        <i class="fas fa-times text-2xl"></i>
                    </button>
                </div>
                
                <div class="space-y-6">
                    <!-- Node.js Backend -->
                    <div class="bg-gray-50 rounded-lg p-4">
                        <h3 class="text-lg font-bold text-green-600 mb-3">
                            <i class="fab fa-node-js mr-2"></i>
                            Node.js Backend (server.js)
                        </h3>
                        <pre class="bg-gray-800 text-green-400 p-4 rounded text-sm overflow-x-auto"><code>const express = require('express');
const cors = require('cors');
const axios = require('axios');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());
app.use(express.static('public'));

// TikTok download endpoint
app.post('/api/download', async (req, res) => {
    try {
        const { url } = req.body;
        
        if (!url || !url.includes('tiktok.com')) {
            return res.status(400).json({
                success: false,
                message: 'Invalid TikTok URL'
            });
        }

        // Multiple API attempts
        const apis = [
            `https://tikwm.com/api/?url=${encodeURIComponent(url)}`,
            `https://api.tiklydown.eu.org/api/download?url=${encodeURIComponent(url)}`,
            `https://snaptik.app/abc?url=${encodeURIComponent(url)}`
        ];

        for (let apiUrl of apis) {
            try {
                const response = await axios.get(apiUrl, {
                    headers: {
                        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
                    },
                    timeout: 10000
                });

                if (response.data && (response.data.data || response.data.video)) {
                    return res.json({
                        success: true,
                        data: {
                            video: response.data.data?.play || response.data.video,
                            title: response.data.data?.title || response.data.title || 'TikTok Video',
                            author: response.data.data?.author?.unique_id || 'TikTok User',
                            thumbnail: response.data.data?.cover || response.data.thumbnail
                        }
                    });
                }
            } catch (apiError) {
                console.log(`API ${apiUrl} failed:`, apiError.message);
                continue;
            }
        }

        res.status(404).json({
            success: false,
            message: 'Video not found or unavailable'
        });

    } catch (error) {
        console.error('Download error:', error);
        res.status(500).json({
            success: false,
            message: 'Server error'
        });
    }
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});

// package.json
{
  "name": "tiktok-downloader",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "axios": "^1.4.0"
  }
}</code></pre>
                    </div>

                    <!-- Python Backend -->
                    <div class="bg-gray-50 rounded-lg p-4">
                        <h3 class="text-lg font-bold text-blue-600 mb-3">
                            <i class="fab fa-python mr-2"></i>
                            Python Flask Backend (app.py)
                        </h3>
                        <pre class="bg-gray-800 text-blue-400 p-4 rounded text-sm overflow-x-auto"><code>from flask import Flask, request, jsonify, send_from_directory
from flask_cors import CORS
import requests
import json
import re
import yt_dlp

app = Flask(__name__)
CORS(app)

@app.route('/')
def index():
    return send_from_directory('.', 'index.html')

@app.route('/api/download', methods=['POST'])
def download_video():
    try:
        data = request.get_json()
        url = data.get('url')
        
        if not url or 'tiktok.com' not in url:
            return jsonify({
                'success': False,
                'message': 'Invalid TikTok URL'
            }), 400

        # Method 1: Using yt-dlp
        try:
            ydl_opts = {
                'quiet': True,
                'no_warnings': True,
                'extractaudio': False,
                'format': 'best'
            }
            
            with yt_dlp.YoutubeDL(ydl_opts) as ydl:
                info = ydl.extract_info(url, download=False)
                
                return jsonify({
                    'success': True,
                    'data': {
                        'video': info.get('url'),
                        'title': info.get('title', 'TikTok Video'),
                        'author': info.get('uploader', 'TikTok User'),
                        'thumbnail': info.get('thumbnail')
                    }
                })
        except Exception as e:
            print(f"yt-dlp failed: {e}")

        # Method 2: API fallback
        apis = [
            f"https://tikwm.com/api/?url={url}",
            f"https://api.tiklydown.eu.org/api/download?url={url}"
        ]

        for api_url in apis:
            try:
                response = requests.get(api_url, timeout=10)
                if response.status_code == 200:
                    data = response.json()
                    if data and (data.get('data') or data.get('video')):
                        return jsonify({
                            'success': True,
                            'data': {
                                'video': data.get('data', {}).get('play') or data.get('video'),
                                'title': data.get('data', {}).get('title') or 'TikTok Video',
                                'author': data.get('data', {}).get('author', {}).get('unique_id') or 'TikTok User'
                            }
                        })
            except Exception as e:
                continue

        return jsonify({
            'success': False,
            'message': 'Video not found'
        }), 404

    except Exception as e:
        return jsonify({
            'success': False,
            'message': 'Server error'
        }), 500

if __name__ == '__main__':
    app.run(debug=True, port=5000)

# requirements.txt
Flask==2.3.2
Flask-CORS==4.0.0
requests==2.31.0
yt-dlp==2023.7.6</code></pre>
                    </div>

                    <!-- PHP Backend -->
                    <div class="bg-gray-50 rounded-lg p-4">
                        <h3 class="text-lg font-bold text-purple-600 mb-3">
                            <i class="fab fa-php mr-2"></i>
                            PHP Backend (api.php)
                        </h3>
                        <pre class="bg-gray-800 text-purple-400 p-4 rounded text-sm overflow-x-auto"><code>&lt;?php
header('Content-Type: application/json');
header('Access-Control-Allow-Origin: *');
header('Access-Control-Allow-Methods: POST, GET, OPTIONS');
header('Access-Control-Allow-Headers: Content-Type');

if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
    exit(0);
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $input = json_decode(file_get_contents('php://input'), true);
    $url = $input['url'] ?? '';
    
    if (empty($url) || strpos($url, 'tiktok.com') === false) {
        http_response_code(400);
        echo json_encode([
            'success' => false,
            'message' => 'Invalid TikTok URL'
        ]);
        exit;
    }
    
    // Multiple API attempts
    $apis = [
        "https://tikwm.com/api/?url=" . urlencode($url),
        "https://api.tiklydown.eu.org/api/download?url=" . urlencode($url)
    ];
    
    foreach ($apis as $apiUrl) {
        $ch = curl_init();
        curl_setopt($ch, CURLOPT_URL, $apiUrl);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
        curl_setopt($ch, CURLOPT_TIMEOUT, 30);
        curl_setopt($ch, CURLOPT_USERAGENT, 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36');
        
        $response = curl_exec($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);
        
        if ($httpCode === 200 && $response) {
            $data = json_decode($response, true);
            
            if ($data && (isset($data['data']) || isset($data['video']))) {
                echo json_encode([
                    'success' => true,
                    'data' => [
                        'video' => $data['data']['play'] ?? $data['video'] ?? '',
                        'title' => $data['data']['title'] ?? $data['title'] ?? 'TikTok Video',
                        'author' => $data['data']['author']['unique_id'] ?? 'TikTok User',
                        'thumbnail' => $data['data']['cover'] ?? $data['thumbnail'] ?? ''
                    ]
                ]);
                exit;
            }
        }
    }
    
    http_response_code(404);
    echo json_encode([
        'success' => false,
        'message' => 'Video not found'
    ]);
} else {
    http_response_code(405);
    echo json_encode([
        'success' => false,
        'message' => 'Method not allowed'
    ]);
}
?&gt;</code></pre>
                    </div>

                    <!-- Hosting Instructions -->
                    <div class="bg-gradient-to-r from-green-50 to-blue-50 rounded-lg p-6">
                        <h3 class="text-lg font-bold text-gray-800 mb-4">
                            <i class="fas fa-cloud-upload-alt mr-2"></i>
                            Panduan Hosting
                        </h3>
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                            <div class="bg-white rounded-lg p-4">
                                <h4 class="font-bold text-green-600 mb-2">Heroku (Node.js)</h4>
                                <ol class="text-sm text-gray-600 space-y-1">
                                    <li>1. Install Heroku CLI</li>
                                    <li>2. heroku create app-name</li>
                                    <li>3. git push heroku main</li>
                                    <li>4. heroku open</li>
                                </ol>
                            </div>
                            <div class="bg-white rounded-lg p-4">
                                <h4 class="font-bold text-blue-600 mb-2">PythonAnywhere</h4>
                                <ol class="text-sm text-gray-600 space-y-1">
                                    <li>1. Upload app.py</li>
                                    <li>2. Install requirements</li>
                                    <li>3. Configure WSGI</li>
                                    <li>4. Reload web app</li>
                                </ol>
                            </div>
                            <div class="bg-white rounded-lg p-4">
                                <h4 class="font-bold text-purple-600 mb-2">Shared Hosting</h4>
                                <ol class="text-sm text-gray-600 space-y-1">
                                    <li>1. Upload via FTP</li>
                                    <li>2. Place api.php in root</li>
                                    <li>3. Update .htaccess</li>
                                    <li>4. Test API endpoint</li>
                                </ol>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="glass-effect mt-16">
        <div class="container mx-auto px-6 py-8">
            <div class="text-center">
                <div class="flex items-center justify-center space-x-3 mb-4">
                    <div class="w-8 h-8 bg-white rounded-full flex items-center justify-center">
                        <i class="fas fa-download text-purple-600"></i>
                    </div>
                    <span class="text-xl font-bold text-white">Ridz Downloader</span>
                </div>
                <p class="text-purple-200 mb-4">Download video TikTok terbaik dan tercepat</p>
                <div class="flex justify-center space-x-6 mb-4">
                    <a href="#" class="text-purple-200 hover:text-white transition-colors">
                        <i class="fab fa-twitter text-xl"></i>
                    </a>
                    <a href="#" class="text-purple-200 hover:text-white transition-colors">
                        <i class="fab fa-instagram text-xl"></i>
                    </a>
                    <a href="#" class="text-purple-200 hover:text-white transition-colors">
                        <i class="fab fa-telegram text-xl"></i>
                    </a>
                </div>
                <p class="text-sm text-purple-300">© 2024 Ridz Downloader. Semua hak dilindungi.</p>
                <p class="text-xs text-purple-400 mt-2">
                    <strong>Production Ready:</strong> Dengan backend code di atas, website ini siap untuk hosting!
                </p>
            </div>
        </div>
    </footer>

    <script>
        // Counter animation
        function animateCounter() {
            const counter = document.getElementById('downloadCount');
            const target = 1234567;
            let current = 0;
            const increment = target / 100;
            
            const timer = setInterval(() => {
                current += increment;
                if (current >= target) {
                    current = target;
                    clearInterval(timer);
                }
                counter.textContent = Math.floor(current).toLocaleString('id-ID');
            }, 20);
        }

        // Advanced download system with backend API
        async function downloadVideo() {
            const urlInput = document.getElementById('videoUrl');
            const url = urlInput.value.trim();
            
            if (!url) {
                alert('Silakan masukkan link video TikTok terlebih dahulu!');
                return;
            }
            
            if (!url.includes('tiktok.com')) {
                alert('Link tidak valid! Pastikan Anda memasukkan link TikTok yang benar.');
                return;
            }
            
            // Show progress
            const progressContainer = document.getElementById('progressContainer');
            const progressBar = document.getElementById('progressBar');
            const progressText = document.getElementById('progressText');
            const videoPreview = document.getElementById('videoPreview');
            
            progressContainer.classList.remove('hidden');
            videoPreview.classList.add('hidden');
            
            let progress = 0;
            const progressInterval = setInterval(() => {
                progress += Math.random() * 8;
                if (progress >= 95) {
                    progress = 95;
                }
                progressBar.style.width = progress + '%';
            }, 200);
            
            try {
                // Use backend API for download
                progressText.textContent = 'Menghubungi server backend...';
                
                const response = await fetch('/api/download', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({ url: url })
                });
                
                if (!response.ok) {
                    throw new Error(`HTTP error! status: ${response.status}`);
                }
                
                const videoData = await response.json();
                
                clearInterval(progressInterval);
                progressBar.style.width = '100%';
                progressText.textContent = 'Selesai!';
                
                setTimeout(() => {
                    progressContainer.classList.add('hidden');
                    
                    if (videoData.success && videoData.data) {
                        showVideoPreview(videoData.data, url);
                    } else {
                        showAdvancedDownloadOptions(url);
                    }
                }, 1000);
                
            } catch (error) {
                console.error('Download error:', error);
                clearInterval(progressInterval);
                progressContainer.classList.add('hidden');
                
                // Fallback to client-side methods
                progressText.textContent = 'Mencoba metode alternatif...';
                await tryClientSideMethods(url);
            }
        }
        
        // Fallback client-side methods
        async function tryClientSideMethods(url) {
            const progressContainer = document.getElementById('progressContainer');
            const progressBar = document.getElementById('progressBar');
            const progressText = document.getElementById('progressText');
            const videoPreview = document.getElementById('videoPreview');
            
            progressContainer.classList.remove('hidden');
            
            let progress = 0;
            const progressInterval = setInterval(() => {
                progress += Math.random() * 8;
                if (progress >= 95) {
                    progress = 95;
                }
                progressBar.style.width = progress + '%';
            }, 200);
            
            try {
                // Method 1: Try CORS proxy with multiple APIs
                progressText.textContent = 'Mencoba metode download 1...';
                let videoData = await tryProxyMethod(url);
                
                if (!videoData) {
                    // Method 2: Try iframe extraction
                    progressText.textContent = 'Mencoba metode download 2...';
                    videoData = await tryIframeMethod(url);
                }
                
                if (!videoData) {
                    // Method 3: Try direct video extraction
                    progressText.textContent = 'Mencoba metode download 3...';
                    videoData = await tryDirectMethod(url);
                }
                
                if (!videoData) {
                    // Method 4: Try web scraping approach
                    progressText.textContent = 'Mencoba metode download 4...';
                    videoData = await tryScrapingMethod(url);
                }
                
                clearInterval(progressInterval);
                progressBar.style.width = '100%';
                progressText.textContent = 'Selesai!';
                
                setTimeout(() => {
                    progressContainer.classList.add('hidden');
                    
                    if (videoData) {
                        showVideoPreview(videoData, url);
                    } else {
                        showAdvancedDownloadOptions(url);
                    }
                }, 1000);
                
            } catch (error) {
                console.error('Download error:', error);
                clearInterval(progressInterval);
                progressContainer.classList.add('hidden');
                showAdvancedDownloadOptions(url);
            }
        }
        
        // Method 1: CORS Proxy approach
        async function tryProxyMethod(url) {
            const proxies = [
                'https://api.allorigins.win/raw?url=',
                'https://cors-anywhere.herokuapp.com/',
                'https://api.codetabs.com/v1/proxy?quest='
            ];
            
            const apis = [
                `https://tikwm.com/api/?url=${encodeURIComponent(url)}`,
                `https://api.tiklydown.eu.org/api/download?url=${encodeURIComponent(url)}`,
                `https://snaptik.app/abc?url=${encodeURIComponent(url)}`,
                `https://ssstik.io/abc?url=${encodeURIComponent(url)}`
            ];
            
            for (let proxy of proxies) {
                for (let api of apis) {
                    try {
                        const response = await fetch(proxy + encodeURIComponent(api), {
                            method: 'GET',
                            headers: {
                                'Accept': 'application/json',
                                'X-Requested-With': 'XMLHttpRequest'
                            }
                        });
                        
                        if (response.ok) {
                            const data = await response.json();
                            if (data && (data.data || data.video || data.play)) {
                                return data;
                            }
                        }
                    } catch (e) {
                        continue;
                    }
                }
            }
            return null;
        }
        
        // Method 2: Iframe extraction
        async function tryIframeMethod(url) {
            try {
                // Create hidden iframe to load TikTok page
                const iframe = document.createElement('iframe');
                iframe.style.display = 'none';
                iframe.src = url;
                document.body.appendChild(iframe);
                
                return new Promise((resolve) => {
                    iframe.onload = () => {
                        try {
                            // Try to extract video URL from iframe
                            const iframeDoc = iframe.contentDocument || iframe.contentWindow.document;
                            const videoElements = iframeDoc.querySelectorAll('video');
                            
                            if (videoElements.length > 0) {
                                const videoSrc = videoElements[0].src;
                                if (videoSrc) {
                                    document.body.removeChild(iframe);
                                    resolve({
                                        video: videoSrc,
                                        title: 'Video TikTok',
                                        author: 'TikTok User'
                                    });
                                    return;
                                }
                            }
                        } catch (e) {
                            console.log('Iframe method failed:', e);
                        }
                        
                        document.body.removeChild(iframe);
                        resolve(null);
                    };
                    
                    // Timeout after 5 seconds
                    setTimeout(() => {
                        document.body.removeChild(iframe);
                        resolve(null);
                    }, 5000);
                });
            } catch (e) {
                return null;
            }
        }
        
        // Method 3: Direct video extraction
        async function tryDirectMethod(url) {
            try {
                // Try to get video ID from URL
                const videoId = extractVideoId(url);
                if (!videoId) return null;
                
                // Try direct TikTok API endpoints
                const directUrls = [
                    `https://www.tiktok.com/api/item/detail/?itemId=${videoId}`,
                    `https://m.tiktok.com/api/item/detail/?itemId=${videoId}`,
                    `https://api.tiktokv.com/aweme/v1/aweme/detail/?aweme_id=${videoId}`
                ];
                
                for (let apiUrl of directUrls) {
                    try {
                        const response = await fetch(apiUrl, {
                            headers: {
                                'User-Agent': 'Mozilla/5.0 (iPhone; CPU iPhone OS 14_0 like Mac OS X)',
                                'Accept': 'application/json'
                            }
                        });
                        
                        if (response.ok) {
                            const data = await response.json();
                            if (data && data.itemInfo && data.itemInfo.itemStruct) {
                                const item = data.itemInfo.itemStruct;
                                return {
                                    video: item.video.playAddr,
                                    title: item.desc,
                                    author: item.author.uniqueId
                                };
                            }
                        }
                    } catch (e) {
                        continue;
                    }
                }
            } catch (e) {
                return null;
            }
            return null;
        }
        
        // Method 4: Web scraping approach
        async function tryScrapingMethod(url) {
            try {
                // Try to fetch the TikTok page directly
                const response = await fetch(url, {
                    headers: {
                        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
                    }
                });
                
                if (response.ok) {
                    const html = await response.text();
                    
                    // Look for video URLs in the HTML
                    const videoRegex = /"playAddr":"([^"]+)"/g;
                    const match = videoRegex.exec(html);
                    
                    if (match && match[1]) {
                        const videoUrl = match[1].replace(/\\u002F/g, '/');
                        return {
                            video: videoUrl,
                            title: 'Video TikTok',
                            author: 'TikTok User'
                        };
                    }
                }
            } catch (e) {
                return null;
            }
            return null;
        }
        
        // Extract video ID from TikTok URL
        function extractVideoId(url) {
            const patterns = [
                /\/video\/(\d+)/,
                /\/v\/(\d+)/,
                /\/t\/(\w+)/,
                /vm\.tiktok\.com\/(\w+)/
            ];
            
            for (let pattern of patterns) {
                const match = url.match(pattern);
                if (match) return match[1];
            }
            return null;
        }
        
        // Show advanced download options when APIs fail
        function showAdvancedDownloadOptions(url) {
            const videoPreview = document.getElementById('videoPreview');
            videoPreview.innerHTML = `
                <div class="bg-white rounded-xl p-6">
                    <div class="text-center mb-6">
                        <i class="fas fa-tools text-4xl text-blue-500 mb-4"></i>
                        <h3 class="text-2xl font-bold text-gray-800 mb-2">Mode Download Lanjutan</h3>
                        <p class="text-gray-600">Pilih metode download alternatif di bawah ini</p>
                    </div>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                        <button onclick="tryBrowserDownload('${url}')" class="bg-gradient-to-r from-blue-500 to-purple-500 text-white py-4 px-6 rounded-lg font-semibold hover:from-blue-600 hover:to-purple-600 transition-all">
                            <i class="fas fa-browser mr-2"></i>
                            Download via Browser
                        </button>
                        <button onclick="tryMobileDownload('${url}')" class="bg-gradient-to-r from-green-500 to-teal-500 text-white py-4 px-6 rounded-lg font-semibold hover:from-green-600 hover:to-teal-600 transition-all">
                            <i class="fas fa-mobile-alt mr-2"></i>
                            Mode Mobile Download
                        </button>
                        <button onclick="tryProxyDownload('${url}')" class="bg-gradient-to-r from-orange-500 to-red-500 text-white py-4 px-6 rounded-lg font-semibold hover:from-orange-600 hover:to-red-600 transition-all">
                            <i class="fas fa-shield-alt mr-2"></i>
                            Download via Proxy
                        </button>
                        <button onclick="tryExtensionDownload('${url}')" class="bg-gradient-to-r from-purple-500 to-pink-500 text-white py-4 px-6 rounded-lg font-semibold hover:from-purple-600 hover:to-pink-600 transition-all">
                            <i class="fas fa-puzzle-piece mr-2"></i>
                            Download Extension
                        </button>
                    </div>
                    
                    <div class="bg-gray-50 rounded-lg p-4 mb-4">
                        <h4 class="font-bold text-gray-800 mb-2">🔧 Tools Download Otomatis:</h4>
                        <div class="grid grid-cols-2 gap-2">
                            <button onclick="openDownloader('snaptik')" class="bg-pink-500 text-white py-2 px-4 rounded text-sm hover:bg-pink-600">SnapTik</button>
                            <button onclick="openDownloader('ssstiktok')" class="bg-red-500 text-white py-2 px-4 rounded text-sm hover:bg-red-600">SSSTikTok</button>
                            <button onclick="openDownloader('tikmate')" class="bg-blue-500 text-white py-2 px-4 rounded text-sm hover:bg-blue-600">TikMate</button>
                            <button onclick="openDownloader('savett')" class="bg-green-500 text-white py-2 px-4 rounded text-sm hover:bg-green-600">SaveTT</button>
                        </div>
                    </div>
                    
                    <div class="bg-blue-50 border border-blue-200 rounded-lg p-4">
                        <h4 class="font-bold text-blue-800 mb-2">💡 Tips Download Berhasil:</h4>
                        <ul class="text-sm text-blue-700 space-y-1">
                            <li>• Pastikan link TikTok valid dan video masih tersedia</li>
                            <li>• Coba gunakan mode incognito/private browsing</li>
                            <li>• Nonaktifkan ad blocker sementara</li>
                            <li>• Gunakan VPN jika video diblokir di region Anda</li>
                            <li>• Coba download di waktu yang berbeda</li>
                        </ul>
                    </div>
                </div>
            `;
            videoPreview.classList.remove('hidden');
            videoPreview.classList.add('slide-in');
        }
        
        function showVideoPreview(videoData, originalUrl) {
            const videoPreview = document.getElementById('videoPreview');
            
            // Extract video URL from different API response formats
            let videoUrl = videoData.video || videoData.play || 
                          (videoData.data && videoData.data.play) ||
                          (videoData.data && videoData.data.wmplay) ||
                          null;
            
            let title = videoData.title || videoData.desc || 'Video TikTok';
            let author = videoData.author || videoData.unique_id || 'TikTok User';
            
            if (videoUrl) {
                videoPreview.innerHTML = `
                    <div class="bg-white rounded-xl p-6">
                        <div class="flex flex-col md:flex-row gap-6">
                            <div class="md:w-1/3">
                                <video controls class="w-full rounded-lg" poster="">
                                    <source src="${videoUrl}" type="video/mp4">
                                    Browser Anda tidak mendukung video HTML5.
                                </video>
                            </div>
                            <div class="md:w-2/3">
                                <h3 class="text-xl font-bold text-gray-800 mb-2">Video Berhasil Ditemukan!</h3>
                                <p class="text-gray-600 mb-2"><strong>@${author}</strong></p>
                                <p class="text-gray-600 mb-4">${title}</p>
                                <div class="space-y-3">
                                    <button onclick="directDownload('${videoUrl}', 'tiktok-video.mp4')" class="w-full bg-green-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-green-600 transition-colors">
                                        <i class="fas fa-download mr-2"></i>
                                        Download Video HD
                                    </button>
                                    <button onclick="openInNewTab('${videoUrl}')" class="w-full bg-blue-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-blue-600 transition-colors">
                                        <i class="fas fa-external-link-alt mr-2"></i>
                                        Buka di Tab Baru
                                    </button>
                                    <button onclick="copyVideoUrl('${videoUrl}')" class="w-full bg-purple-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-purple-600 transition-colors">
                                        <i class="fas fa-copy mr-2"></i>
                                        Copy Link Video
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            } else {
                showDemoPreview(originalUrl);
            }
            
            videoPreview.classList.remove('hidden');
            videoPreview.classList.add('slide-in');
        }
        
        function showDemoPreview(url) {
            const videoPreview = document.getElementById('videoPreview');
            videoPreview.innerHTML = `
                <div class="bg-white rounded-xl p-6">
                    <div class="text-center">
                        <div class="bg-yellow-100 border border-yellow-400 rounded-lg p-4 mb-6">
                            <i class="fas fa-exclamation-triangle text-yellow-600 text-2xl mb-2"></i>
                            <h3 class="text-lg font-bold text-yellow-800 mb-2">Backend Diperlukan</h3>
                            <p class="text-yellow-700">
                                Untuk download yang benar-benar berfungsi, gunakan kode backend yang tersedia di atas.
                                Klik tombol "Lihat Kode Backend" untuk melihat implementasi lengkap.
                            </p>
                        </div>
                        
                        <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
                            <h4 class="font-bold text-blue-800 mb-2">Kode Backend Tersedia:</h4>
                            <ul class="text-left text-blue-700 space-y-1">
                                <li>• Node.js + Express (Heroku ready)</li>
                                <li>• Python + Flask (PythonAnywhere ready)</li>
                                <li>• PHP (Shared hosting ready)</li>
                                <li>• Panduan hosting lengkap</li>
                            </ul>
                        </div>
                        
                        <div class="space-y-3">
                            <button onclick="showBackendCode()" class="w-full bg-green-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-green-600 transition-colors">
                                <i class="fas fa-code mr-2"></i>
                                Lihat Kode Backend
                            </button>
                            <button onclick="openTikTokDirectly('${url}')" class="w-full bg-pink-500 text-white py-3 px-6 rounded-lg font-semibold hover:bg-pink-600 transition-colors">
                                <i class="fab fa-tiktok mr-2"></i>
                                Buka Video di TikTok
                            </button>
                        </div>
                    </div>
                </div>
            `;
            videoPreview.classList.remove('hidden');
            videoPreview.classList.add('slide-in');
        }
        
        function directDownload(videoUrl, filename) {
            try {
                const a = document.createElement('a');
                a.href = videoUrl;
                a.download = filename;
                a.target = '_blank';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                
                showNotification('Download dimulai! Periksa folder download Anda.', 'success');
            } catch (error) {
                showNotification('Gagal mendownload. Coba buka di tab baru.', 'error');
            }
        }
        
        function openInNewTab(url) {
            window.open(url, '_blank');
            showNotification('Video dibuka di tab baru!', 'info');
        }
        
        function copyVideoUrl(url) {
            navigator.clipboard.writeText(url).then(() => {
                showNotification('Link video berhasil disalin!', 'success');
            }).catch(() => {
                showNotification('Gagal menyalin link.', 'error');
            });
        }
        
        function openTikTokDirectly(url) {
            window.open(url, '_blank');
        }
        
        function showAlternatives() {
            alert(`Alternatif untuk download video TikTok:
            
1. SnapTik.app
2. SSSTikTok.io  
3. TikMate.online
4. SaveTT.cc
5. MusicallyDown.com

Atau gunakan aplikasi mobile khusus download TikTok.`);
        }
        
        // Backend code modal functions
        function showBackendCode() {
            document.getElementById('backendModal').classList.remove('hidden');
        }
        
        function closeBackendModal() {
            document.getElementById('backendModal').classList.add('hidden');
        }
        
        // Advanced download methods
        function tryBrowserDownload(url) {
            showNotification('Mencoba download via browser...', 'info');
            
            // Create a temporary form to submit to a download service
            const form = document.createElement('form');
            form.method = 'POST';
            form.action = 'https://snaptik.app/abc';
            form.target = '_blank';
            
            const input = document.createElement('input');
            input.type = 'hidden';
            input.name = 'url';
            input.value = url;
            
            form.appendChild(input);
            document.body.appendChild(form);
            form.submit();
            document.body.removeChild(form);
        }
        
        function tryMobileDownload(url) {
            showNotification('Mengalihkan ke mode mobile...', 'info');
            
            // Try mobile user agent approach
            const mobileUrl = url.replace('www.tiktok.com', 'm.tiktok.com');
            window.open(mobileUrl, '_blank');
            
            setTimeout(() => {
                alert(`Instruksi Mobile Download:
1. Tekan dan tahan video
2. Pilih "Save Video" atau "Download"
3. Atau gunakan aplikasi TikTok untuk save video`);
            }, 2000);
        }
        
        function tryProxyDownload(url) {
            showNotification('Mencoba download via proxy...', 'info');
            
            const proxyServices = [
                `https://cors-anywhere.herokuapp.com/${url}`,
                `https://api.allorigins.win/get?url=${encodeURIComponent(url)}`,
                `https://api.codetabs.com/v1/proxy?quest=${encodeURIComponent(url)}`
            ];
            
            // Try each proxy service
            proxyServices.forEach((proxyUrl, index) => {
                setTimeout(() => {
                    window.open(proxyUrl, '_blank');
                }, index * 1000);
            });
        }
        
        function tryExtensionDownload(url) {
            const extensionInfo = `
🔧 BROWSER EXTENSIONS UNTUK DOWNLOAD TIKTOK:

Chrome Extensions:
• TikTok Video Downloader
• Video Downloader Plus
• SaveFrom.net Helper

Firefox Add-ons:
• TikTok Downloader
• Video DownloadHelper
• Easy YouTube Video Downloader

Cara Install:
1. Buka Chrome Web Store / Firefox Add-ons
2. Cari "TikTok Downloader"
3. Install extension
4. Refresh halaman TikTok
5. Klik tombol download yang muncul

Link akan otomatis terbuka di tab baru...`;
            
            alert(extensionInfo);
            window.open(url, '_blank');
        }
        
        function openDownloader(service) {
            const services = {
                snaptik: 'https://snaptik.app',
                ssstiktok: 'https://ssstik.io',
                tikmate: 'https://tikmate.online',
                savett: 'https://savett.cc'
            };
            
            const serviceUrl = services[service];
            if (serviceUrl) {
                window.open(serviceUrl, '_blank');
                showNotification(`Membuka ${service.toUpperCase()}...`, 'info');
                
                setTimeout(() => {
                    alert(`Instruksi untuk ${service.toUpperCase()}:
1. Paste link TikTok Anda di kolom yang tersedia
2. Klik tombol Download/Generate
3. Pilih kualitas video yang diinginkan
4. Klik Download untuk menyimpan video`);
                }, 2000);
            }
        }
        
        function showNotification(message, type) {
            const notification = document.createElement('div');
            const colors = {
                success: 'bg-green-500',
                error: 'bg-red-500', 
                info: 'bg-blue-500'
            };
            
            notification.className = `fixed top-4 right-4 ${colors[type]} text-white px-6 py-3 rounded-lg shadow-lg z-50 slide-in`;
            notification.innerHTML = `<i class="fas fa-info-circle mr-2"></i>${message}`;
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.remove();
            }, 4000);
        }

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Initialize animations
        window.addEventListener('load', () => {
            setTimeout(animateCounter, 1000);
        });

        // Enter key support
        document.getElementById('videoUrl').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                downloadVideo();
            }
        });

        // Close modal when clicking outside
        document.getElementById('backendModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeBackendModal();
            }
        });

        // Demo notification
        setTimeout(() => {
            const notification = document.createElement('div');
            notification.className = 'fixed top-4 right-4 bg-green-500 text-white px-6 py-3 rounded-lg shadow-lg z-50 slide-in';
            notification.innerHTML = '<i class="fas fa-info-circle mr-2"></i>Kode backend lengkap tersedia! Klik "Lihat Kode Backend" untuk hosting.';
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.remove();
            }, 6000);
        }, 3000);
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'972071e91196ce72',t:'MTc1NTY3Nzc0OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
