<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>非遗文化档案库 - 动态版</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Microsoft YaHei', 'Segoe UI', sans-serif;
        }
        
        :root {
            --primary-dark: #0a2463;
            --primary: #1e56a0;
            --primary-light: #4a86e8;
            --primary-lighter: #8ab1f2;
            --secondary: #d4af37;
            --text: #333;
            --text-light: #666;
            --bg-light: #f0f7ff;
            --card-bg: #ffffff;
            --sidebar-bg: linear-gradient(to bottom, #0a2463 0%, #1e56a0 100%);
            --border: #e0e6ef;
        }
        
        body {
            background: var(--bg-light);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }
        
        .header {
            background: white;
            padding: 15px 5%;
            display: flex;
            align-items: center;
            box-shadow: 0 2px 10px rgba(10, 36, 99, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .logo-container {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo {
            height: 60px;
            width: 60px;
            background: var(--primary-light);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 28px;
            color: white;
            box-shadow: 0 0 15px rgba(74, 134, 232, 0.5);
        }
        
        .site-title {
            font-size: 22px;
            font-weight: bold;
            color: var(--primary-dark);
            letter-spacing: 1px;
        }
        
        .auth-controls {
            margin-left: auto;
            display: flex;
            gap: 15px;
        }
        
        .btn {
            background: var(--primary-light);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 30px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 8px rgba(74, 134, 232, 0.3);
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(74, 134, 232, 0.4);
        }
        
        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary-light);
            color: var(--primary-light);
        }
        
        .main-container {
            display: flex;
            flex: 1;
            min-height: calc(100vh - 80px);
        }
        
        .sidebar {
            width: 280px;
            background: var(--sidebar-bg);
            color: white;
            padding: 25px 0;
            height: calc(100vh - 80px);
            overflow-y: auto;
        }
        
        .sidebar-section {
            padding: 0 20px 25px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .sidebar-section h2 {
            font-size: 16px;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        #categories {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        
        #categories li {
            padding: 10px 15px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 15px;
        }
        
        #categories li:hover {
            background: rgba(255, 255, 255, 0.1);
        }
        
        #categories li.active {
            background: rgba(255, 255, 255, 0.15);
            font-weight: bold;
        }
        
        .protection-levels {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .protection-levels button {
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: white;
            padding: 10px 15px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            text-align: left;
            font-size: 15px;
        }
        
        .protection-levels button:hover {
            background: rgba(255, 255, 255, 0.2);
        }
        
        .protection-levels button.active {
            background: var(--primary-light);
            font-weight: bold;
        }
        
        .search-box {
            padding: 20px;
        }
        
        .search-input {
            width: 100%;
            padding: 12px 15px;
            border-radius: 30px;
            border: none;
            background: rgba(255, 255, 255, 0.15);
            color: white;
            font-size: 15px;
            transition: all 0.3s;
        }
        
        .search-input::placeholder {
            color: rgba(255, 255, 255, 0.7);
        }
        
        .search-input:focus {
            outline: none;
            background: rgba(255, 255, 255, 0.25);
            box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.3);
        }
        
        .main-content {
            flex: 1;
            padding: 30px 40px;
            background: var(--bg-light);
        }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }
        
        .section-title {
            font-size: 28px;
            color: var(--primary-dark);
            position: relative;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 60px;
            height: 4px;
            background: var(--primary-light);
            border-radius: 2px;
        }
        
        .content-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 25px;
        }
        
        .archive-card {
            background: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 6px 15px rgba(10, 36, 99, 0.08);
            transition: transform 0.4s ease, box-shadow 0.4s ease;
            position: relative;
            cursor: pointer;
            height: 100%;
            display: flex;
            flex-direction: column;
        }
        
        .archive-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(10, 36, 99, 0.15);
        }
        
        .card-media {
            height: 180px;
            overflow: hidden;
            position: relative;
        }
        
        .card-media img, .card-media video {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .card-media:hover img, .card-media:hover video {
            transform: scale(1.05);
        }
        
        .gradient-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 50%;
            background: linear-gradient(to top, rgba(10, 36, 99, 0.7), transparent);
        }
        
        .card-content {
            padding: 20px;
            flex: 1;
            display: flex;
            flex-direction: column;
        }
        
        .card-title {
            font-size: 20px;
            margin-bottom: 10px;
            color: var(--primary-dark);
            font-weight: bold;
        }
        
        .card-meta {
            display: flex;
            justify-content: space-between;
            color: var(--text-light);
            font-size: 13px;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 1px dashed var(--border);
        }
        
        .card-desc {
            line-height: 1.6;
            color: var(--text-light);
            flex: 1;
            font-size: 14px;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        
        .highlight {
            background-color: #ffeb3b;
            padding: 0 2px;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.6);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            overflow-y: auto;
            padding: 20px;
        }
        
        .modal-content {
            background: white;
            border-radius: 15px;
            width: 90%;
            max-width: 900px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.3);
            animation: modalOpen 0.4s ease;
        }
        
        @keyframes modalOpen {
            from { transform: scale(0.9); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }
        
        .modal-header {
            background: var(--sidebar-bg);
            color: white;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .modal-title {
            font-size: 24px;
            font-weight: bold;
        }
        
        .close {
            position: relative;
            font-size: 28px;
            color: white;
            cursor: pointer;
            width: 30px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .modal-body {
            padding: 30px;
            display: flex;
            flex-direction: column;
        }
        
        .detail-media {
            height: 300px;
            margin-bottom: 25px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .detail-media img, .detail-media video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .detail-info {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
        }
        
        .detail-section {
            flex: 1;
            min-width: 250px;
        }
        
        .detail-label {
            font-weight: 600;
            color: var(--primary-dark);
            margin-bottom: 8px;
            font-size: 15px;
        }
        
        .detail-value {
            color: var(--text);
            line-height: 1.5;
            font-size: 16px;
        }
        
        .detail-content {
            margin-top: 25px;
            padding-top: 20px;
            border-top: 1px solid var(--border);
        }
        
        .detail-content-title {
            font-size: 20px;
            color: var(--primary-dark);
            margin-bottom: 15px;
            font-weight: bold;
        }
        
        .detail-content-text {
            line-height: 1.8;
            color: var(--text);
            font-size: 16px;
        }
        
        .upload-section {
            background: white;
            border-radius: 15px;
            padding: 30px;
            margin-top: 30px;
            box-shadow: 0 10px 30px rgba(10, 36, 99, 0.08);
            text-align: center;
        }
        
        .upload-title {
            font-size: 24px;
            color: var(--primary-dark);
            margin-bottom: 20px;
        }
        
        .upload-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
        }
        
        .file-input {
            display: none;
        }
        
        .upload-btn {
            background: var(--sidebar-bg);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 10px;
            font-size: 18px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 6px 15px rgba(10, 36, 99, 0.3);
        }
        
        .upload-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(10, 36, 99, 0.4);
        }
        
        .upload-status {
            font-size: 16px;
            min-height: 24px;
            color: var(--primary-light);
            font-weight: bold;
        }
        
        footer {
            background: var(--sidebar-bg);
            color: white;
            padding: 30px 5%;
            text-align: center;
        }
        
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .footer-title {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 15px;
        }
        
        .footer-text {
            font-size: 14px;
            opacity: 0.8;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--primary-dark);
        }
        
        .form-input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 16px;
            transition: all 0.3s ease;
        }
        
        .form-input:focus {
            outline: none;
            border-color: var(--primary-light);
            box-shadow: 0 0 0 2px rgba(74, 134, 232, 0.2);
        }
        
        .form-textarea {
            resize: vertical;
            min-height: 100px;
        }
        
        .auth-modal .modal-content {
            max-width: 500px;
        }
        
        .tab-container {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--border);
        }
        
        .tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            font-weight: 600;
            color: var(--text-light);
            transition: all 0.3s ease;
            border-bottom: 2px solid transparent;
        }
        
        .tab.active {
            color: var(--primary-light);
            border-bottom-color: var(--primary-light);
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .assets-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .asset-card {
            background: var(--card-bg);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(10, 36, 99, 0.08);
            transition: transform 0.3s ease;
        }
        
        .asset-card:hover {
            transform: translateY(-2px);
        }
        
        .asset-preview {
            height: 120px;
            overflow: hidden;
            position: relative;
        }
        
        .asset-preview img, .asset-preview video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .asset-info {
            padding: 10px;
            font-size: 12px;
            color: var(--text-light);
        }
        
        .asset-name {
            font-weight: 600;
            margin-bottom: 5px;
            color: var(--primary-dark);
        }
        
        .spinner {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 2px solid rgba(74, 134, 232, 0.3);
            border-radius: 50%;
            border-top-color: var(--primary-light);
            animation: spin 1s ease-in-out infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        .error-message {
            color: #dc3545;
            font-size: 14px;
            margin-top: 5px;
        }
        
        .success-message {
            color: #28a745;
            font-size: 14px;
            margin-top: 5px;
        }
        
        @media (max-width: 768px) {
            .main-container {
                flex-direction: column;
            }
            
            .sidebar {
                width: 100%;
                height: auto;
                max-height: 300px;
            }
            
            .main-content {
                padding: 20px;
            }
            
            .content-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div id="root"></div>
    <script src="https://cdn.jsdelivr.net/npm/react@18/umd/react.development.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
        const { useState, useEffect } = React;

        function App() {
            const [heritages, setHeritages] = useState([]);
            const [assets, setAssets] = useState([]);
            const [users, setUsers] = useState([]);
            const [isModalOpen, setIsModalOpen] = useState(false);
            const [isAuthModalOpen, setIsAuthModalOpen] = useState(false);
            const [activeTab, setActiveTab] = useState('login');
            const [selectedHeritage, setSelectedHeritage] = useState(null);
            const [isLoading, setIsLoading] = useState(false);
            const [error, setError] = useState('');
            const [success, setSuccess] = useState('');
            const [user, setUser] = useState(null);
            const [token, setToken] = useState(localStorage.getItem('token'));
            
            // 登录表单状态
            const [loginForm, setLoginForm] = useState({
                email: '',
                password: ''
            });
            
            // 注册表单状态
            const [registerForm, setRegisterForm] = useState({
                username: '',
                email: '',
                password: ''
            });
            
            // 上传表单状态
            const [uploadForm, setUploadForm] = useState({
                heritageId: '',
                files: []
            });
            
            // 筛选状态
            const [selectedCategory, setSelectedCategory] = useState('专业数据');
            const [selectedLevel, setSelectedLevel] = useState('国家级');
            const [searchQuery, setSearchQuery] = useState('');

            // 初始化数据
            useEffect(() => {
                initializeData();
            }, []);

            // 获取用户信息
            useEffect(() => {
                if (token) {
                    fetchUserInfo();
                }
            }, [token]);

            // 初始化数据
            const initializeData = () => {
                // 检查是否已有数据
                if (!localStorage.getItem('heritages')) {
                    // 初始化非遗项目数据
                    const initialHeritages = [
                        {
                            _id: '1',
                            name: '京剧',
                            category: '传统戏剧',
                            protectionLevel: '国家级',
                            inheritor: '梅兰芳',
                            year: '2006',
                            description: '京剧是中国的国粹，是中国戏曲中最具代表性的剧种之一，融合了唱、念、做、打等多种艺术形式。',
                            images: []
                        },
                        {
                            _id: '2',
                            name: '剪纸',
                            category: '传统美术',
                            protectionLevel: '国家级',
                            inheritor: '张永寿',
                            year: '2006',
                            description: '剪纸是中国传统的民间艺术，通过剪刀或刻刀在纸上剪刻出各种图案，常用于节日装饰和祈福。',
                            images: []
                        },
                        {
                            _id: '3',
                            name: '端午节',
                            category: '传统节日',
                            protectionLevel: '国家级',
                            inheritor: '全民',
                            year: '2006',
                            description: '端午节是中国传统节日，每年农历五月初五，人们通过吃粽子、赛龙舟等活动纪念屈原。',
                            images: []
                        }
                    ];
                    localStorage.setItem('heritages', JSON.stringify(initialHeritages));
                }

                if (!localStorage.getItem('assets')) {
                    localStorage.setItem('assets', JSON.stringify([]));
                }

                if (!localStorage.getItem('users')) {
                    localStorage.setItem('users', JSON.stringify([]));
                }

                // 加载数据
                loadData();
            };

            // 加载数据
            const loadData = () => {
                const storedHeritages = JSON.parse(localStorage.getItem('heritages') || '[]');
                const storedAssets = JSON.parse(localStorage.getItem('assets') || '[]');
                const storedUsers = JSON.parse(localStorage.getItem('users') || '[]');
                
                setHeritages(storedHeritages);
                setAssets(storedAssets);
                setUsers(storedUsers);
            };

            // 获取用户信息
            const fetchUserInfo = () => {
                try {
                    const storedUsers = JSON.parse(localStorage.getItem('users') || '[]');
                    const decodedToken = JSON.parse(atob(token.split('.')[1]));
                    const userData = storedUsers.find(u => u._id === decodedToken.userId);
                    
                    if (userData) {
                        setUser(userData);
                    } else {
                        localStorage.removeItem('token');
                        setToken(null);
                    }
                } catch (error) {
                    console.error('获取用户信息失败:', error);
                    localStorage.removeItem('token');
                    setToken(null);
                }
            };

            // 登录
            const handleLogin = (e) => {
                e.preventDefault();
                try {
                    setIsLoading(true);
                    setError('');
                    
                    const storedUsers = JSON.parse(localStorage.getItem('users') || '[]');
                    const userData = storedUsers.find(u => u.email === loginForm.email);
                    
                    if (!userData) {
                        setError('用户不存在');
                        return;
                    }
                    
                    if (userData.password !== loginForm.password) {
                        setError('密码错误');
                        return;
                    }
                    
                    // 生成token
                    const token = generateToken(userData._id);
                    localStorage.setItem('token', token);
                    setToken(token);
                    setUser(userData);
                    setSuccess('登录成功');
                    
                    setTimeout(() => {
                        setIsAuthModalOpen(false);
                        setSuccess('');
                    }, 1000);
                } catch (error) {
                    console.error('登录失败:', error);
                    setError('登录失败，请检查网络连接');
                } finally {
                    setIsLoading(false);
                }
            };

            // 注册
            const handleRegister = (e) => {
                e.preventDefault();
                try {
                    setIsLoading(true);
                    setError('');
                    
                    const storedUsers = JSON.parse(localStorage.getItem('users') || '[]');
                    
                    // 检查邮箱是否已存在
                    if (storedUsers.some(u => u.email === registerForm.email)) {
                        setError('邮箱已被注册');
                        return;
                    }
                    
                    // 创建新用户
                    const newUser = {
                        _id: Date.now().toString(),
                        username: registerForm.username,
                        email: registerForm.email,
                        password: registerForm.password
                    };
                    
                    // 保存用户
                    const updatedUsers = [...storedUsers, newUser];
                    localStorage.setItem('users', JSON.stringify(updatedUsers));
                    setUsers(updatedUsers);
                    
                    // 生成token
                    const token = generateToken(newUser._id);
                    localStorage.setItem('token', token);
                    setToken(token);
                    setUser(newUser);
                    setSuccess('注册成功');
                    
                    setTimeout(() => {
                        setIsAuthModalOpen(false);
                        setSuccess('');
                    }, 1000);
                } catch (error) {
                    console.error('注册失败:', error);
                    setError('注册失败，请检查网络连接');
                } finally {
                    setIsLoading(false);
                }
            };

            // 登出
            const handleLogout = () => {
                localStorage.removeItem('token');
                setToken(null);
                setUser(null);
            };

            // 上传文件
            const handleUpload = async (e) => {
                e.preventDefault();
                try {
                    setIsLoading(true);
                    setError('');
                    
                    if (!uploadForm.heritageId) {
                        setError('请选择非遗项目');
                        return;
                    }
                    
                    if (uploadForm.files.length === 0) {
                        setError('请选择文件');
                        return;
                    }
                    
                    const storedAssets = JSON.parse(localStorage.getItem('assets') || '[]');
                    const newAssets = [];
                    
                    // 处理文件
                    for (const file of uploadForm.files) {
                        // 读取文件为base64
                        const base64 = await readFileAsBase64(file);
                        
                        const newAsset = {
                            _id: Date.now().toString() + Math.random().toString(36).substr(2, 9),
                            heritageId: uploadForm.heritageId,
                            userId: user._id,
                            filename: file.name,
                            originalName: file.name,
                            path: base64,
                            size: file.size,
                            type: file.type,
                            createdAt: new Date().toISOString()
                        };
                        
                        newAssets.push(newAsset);
                    }
                    
                    // 保存资产
                    const updatedAssets = [...storedAssets, ...newAssets];
                    localStorage.setItem('assets', JSON.stringify(updatedAssets));
                    setAssets(updatedAssets);
                    
                    setSuccess('文件上传成功');
                    setUploadForm({ heritageId: '', files: [] });
                    
                    setTimeout(() => {
                        setSuccess('');
                    }, 2000);
                } catch (error) {
                    console.error('文件上传失败:', error);
                    setError('文件上传失败，请检查网络连接');
                } finally {
                    setIsLoading(false);
                }
            };

            // 读取文件为base64
            const readFileAsBase64 = (file) => {
                return new Promise((resolve, reject) => {
                    const reader = new FileReader();
                    reader.onload = () => resolve(reader.result);
                    reader.onerror = error => reject(error);
                    reader.readAsDataURL(file);
                });
            };

            // 生成token
            const generateToken = (userId) => {
                const payload = {
                    userId,
                    exp: Math.floor(Date.now() / 1000) + (60 * 60 * 24 * 7) // 7天过期
                };
                
                // 简单的base64编码，实际项目中应该使用JWT库
                const encodedPayload = btoa(JSON.stringify(payload));
                return `token.${encodedPayload}.signature`;
            };

            // 处理文件选择
            const handleFileChange = (e) => {
                setUploadForm({
                    ...uploadForm,
                    files: Array.from(e.target.files)
                });
            };

            // 打开详情模态框
            const openDetailModal = (heritage) => {
                setSelectedHeritage(heritage);
                setIsModalOpen(true);
            };

            // 关闭模态框
            const closeModal = () => {
                setIsModalOpen(false);
                setSelectedHeritage(null);
            };

            // 关闭认证模态框
            const closeAuthModal = () => {
                setIsAuthModalOpen(false);
                setError('');
                setSuccess('');
            };

            // 切换标签
            const switchTab = (tab) => {
                setActiveTab(tab);
                setError('');
                setSuccess('');
            };
            
            // 筛选非遗项目
            const filteredHeritages = heritages.filter(heritage => {
                const matchesCategory = selectedCategory === '专业数据' || heritage.category === selectedCategory;
                const matchesLevel = selectedLevel === '国家级' || heritage.protectionLevel === selectedLevel;
                const matchesSearch = searchQuery === '' || 
                    heritage.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
                    heritage.description.toLowerCase().includes(searchQuery.toLowerCase());
                return matchesCategory && matchesLevel && matchesSearch;
            });

            return (
                <div className="app">
                    {/* 头部 */}
                    <header className="header">
                        <div className="logo-container">
                            <div className="logo">非</div>
                            <div className="site-title">非遗文化档案库</div>
                        </div>
                        <div className="auth-controls">
                            {user ? (
                                <>
                                    <span className="user-info" style={{ color: 'var(--primary-dark)', fontWeight: 'bold', alignSelf: 'center' }}>欢迎，{user.username}</span>
                                    <button className="btn btn-outline" onClick={handleLogout}>登出</button>
                                </>
                            ) : (
                                <>
                                    <button className="btn btn-outline" onClick={() => setIsAuthModalOpen(true)}>登录</button>
                                    <button className="btn" onClick={() => setIsAuthModalOpen(true)}>注册</button>
                                </>
                            )}
                        </div>
                    </header>

                    {/* 主容器 */}
                    <div className="main-container">
                        {/* 侧边栏 */}
                        <aside className="sidebar">
                            <div className="sidebar-section">
                                <h2>功能分类</h2>
                                <ul id="categories">
                                    <li 
                                        className={selectedCategory === '专业数据' ? 'active' : ''}
                                        onClick={() => setSelectedCategory('专业数据')}
                                    >专业数据</li>
                                    <li 
                                        className={selectedCategory === '商业数据' ? 'active' : ''}
                                        onClick={() => setSelectedCategory('商业数据')}
                                    >商业数据</li>
                                    <li 
                                        className={selectedCategory === '功能管理' ? 'active' : ''}
                                        onClick={() => setSelectedCategory('功能管理')}
                                    >功能管理</li>
                                    <li 
                                        className={selectedCategory === '功能专利' ? 'active' : ''}
                                        onClick={() => setSelectedCategory('功能专利')}
                                    >功能专利</li>
                                </ul>
                            </div>
                            <div className="sidebar-section">
                                <h2>保护级别</h2>
                                <div className="protection-levels">
                                    <button 
                                        className={selectedLevel === '国家级' ? 'active' : ''}
                                        onClick={() => setSelectedLevel('国家级')}
                                    >国家级</button>
                                    <button 
                                        className={selectedLevel === '省级' ? 'active' : ''}
                                        onClick={() => setSelectedLevel('省级')}
                                    >省级</button>
                                    <button 
                                        className={selectedLevel === '市级' ? 'active' : ''}
                                        onClick={() => setSelectedLevel('市级')}
                                    >市级</button>
                                    <button 
                                        className={selectedLevel === '县级' ? 'active' : ''}
                                        onClick={() => setSelectedLevel('县级')}
                                    >县级</button>
                                </div>
                            </div>
                            <div className="search-box">
                                <input 
                                    type="text" 
                                    className="search-input" 
                                    placeholder="搜索非遗档案..."
                                    value={searchQuery}
                                    onChange={(e) => setSearchQuery(e.target.value)}
                                />
                            </div>
                        </aside>

                        {/* 主内容区 */}
                        <main className="main-content">
                            <div className="section-header">
                                <h1 className="section-title">非遗文化档案</h1>
                                {user && (
                                    <button 
                                        className="btn"
                                    >
                                        上传数字资产
                                    </button>
                                )}
                            </div>

                            {/* 非遗项目网格 */}
                            <div className="content-grid">
                                {filteredHeritages.length === 0 ? (
                                    <div style={{ gridColumn: '1 / -1', textAlign: 'center', padding: '50px' }}>
                                        <p>暂无非遗项目数据</p>
                                    </div>
                                ) : (
                                    filteredHeritages.map(heritage => (
                                        <div 
                                            key={heritage._id} 
                                            className="archive-card"
                                            onClick={() => openDetailModal(heritage)}
                                        >
                                            <div className="card-media">
                                                {heritage.images && heritage.images.length > 0 ? (
                                                    <img 
                                                        src={heritage.images[0]} 
                                                        alt={heritage.name}
                                                    />
                                                ) : (
                                                    <div style={{ 
                                                        width: '100%', 
                                                        height: '100%', 
                                                        background: 'var(--primary-lighter)',
                                                        display: 'flex',
                                                        alignItems: 'center',
                                                        justifyContent: 'center',
                                                        color: 'white',
                                                        fontSize: '24px'
                                                    }}>
                                                        无图片
                                                    </div>
                                                )}
                                                <div className="gradient-overlay"></div>
                                            </div>
                                            <div className="card-content">
                                                <h3 className="card-title">{heritage.name}</h3>
                                                <div className="card-meta">
                                                    <span>类别: {heritage.category}</span>
                                                    <span>级别: {heritage.protectionLevel}</span>
                                                </div>
                                                <div className="card-desc">
                                                    {heritage.description || '暂无描述'}
                                                </div>
                                            </div>
                                        </div>
                                    ))
                                )}
                            </div>

                            {/* 数字资产上传区域 */}
                            {user && (
                                <div className="upload-section">
                                    <h2 className="upload-title">上传数字资产</h2>
                                    <form onSubmit={handleUpload} className="upload-container">
                                        <div className="form-group">
                                            <label className="form-label">选择非遗项目</label>
                                            <select 
                                                className="form-input"
                                                value={uploadForm.heritageId}
                                                onChange={(e) => setUploadForm({ ...uploadForm, heritageId: e.target.value })}
                                                required
                                            >
                                                <option value="">请选择</option>
                                                {heritages.map(heritage => (
                                                    <option key={heritage._id} value={heritage._id}>
                                                        {heritage.name}
                                                    </option>
                                                ))}
                                            </select>
                                        </div>
                                        <div className="form-group">
                                            <label className="form-label">选择文件</label>
                                            <input 
                                                type="file" 
                                                className="file-input" 
                                                id="fileInput"
                                                multiple
                                                accept="image/*,video/*"
                                                onChange={handleFileChange}
                                                required
                                            />
                                            <label htmlFor="fileInput" className="upload-btn">
                                                选择文件
                                            </label>
                                            {uploadForm.files.length > 0 && (
                                                <div style={{ marginTop: '10px' }}>
                                                    <p>已选择 {uploadForm.files.length} 个文件</p>
                                                    {uploadForm.files.map((file, index) => (
                                                        <div key={index} style={{ fontSize: '12px', color: 'var(--text-light)' }}>
                                                            {file.name} ({(file.size / 1024 / 1024).toFixed(2)}MB)
                                                        </div>
                                                    ))}
                                                </div>
                                            )}
                                        </div>
                                        <button type="submit" className="btn" disabled={isLoading}>
                                            {isLoading ? (
                                                <>
                                                    <div className="spinner"></div>
                                                    上传中...
                                                </>
                                            ) : (
                                                '上传'
                                            )}
                                        </button>
                                        {error && <p className="error-message">{error}</p>}
                                        {success && <p className="success-message">{success}</p>}
                                    </form>
                                </div>
                            )}
                        </main>
                    </div>

                    {/* 详情模态框 */}
                    <div className="modal" style={{ display: isModalOpen ? 'flex' : 'none' }}>
                        <div className="modal-content">
                            <div className="modal-header">
                                <h2 className="modal-title">{selectedHeritage?.name}</h2>
                                <span className="close" onClick={closeModal}>&times;</span>
                            </div>
                            <div className="modal-body">
                                {selectedHeritage && (
                                    <>
                                        <div className="detail-media">
                                            {selectedHeritage.images && selectedHeritage.images.length > 0 ? (
                                                <img 
                                                    src={selectedHeritage.images[0]} 
                                                    alt={selectedHeritage.name}
                                                />
                                            ) : (
                                                <div style={{ 
                                                    width: '100%', 
                                                    height: '100%', 
                                                    background: 'var(--primary-lighter)',
                                                    display: 'flex',
                                                    alignItems: 'center',
                                                    justifyContent: 'center',
                                                    color: 'white',
                                                    fontSize: '24px'
                                                }}>
                                                    无图片
                                                </div>
                                            )}
                                        </div>
                                        <div className="detail-info">
                                            <div className="detail-section">
                                                <div className="detail-label">类别</div>
                                                <div className="detail-value">{selectedHeritage.category}</div>
                                            </div>
                                            <div className="detail-section">
                                                <div className="detail-label">保护级别</div>
                                                <div className="detail-value">{selectedHeritage.protectionLevel}</div>
                                            </div>
                                            <div className="detail-section">
                                                <div className="detail-label">传承人</div>
                                                <div className="detail-value">{selectedHeritage.inheritor}</div>
                                            </div>
                                            <div className="detail-section">
                                                <div className="detail-label">传承年代</div>
                                                <div className="detail-value">{selectedHeritage.year}</div>
                                            </div>
                                        </div>
                                        <div className="detail-content">
                                            <h3 className="detail-content-title">项目描述</h3>
                                            <p className="detail-content-text">
                                                {selectedHeritage.description || '暂无描述'}
                                            </p>
                                        </div>
                                        <div className="detail-content">
                                            <h3 className="detail-content-title">相关资产</h3>
                                            <div className="assets-grid">
                                                {assets
                                                    .filter(asset => asset.heritageId === selectedHeritage._id)
                                                    .map(asset => (
                                                        <div key={asset._id} className="asset-card">
                                                            <div className="asset-preview">
                                                                {asset.type.startsWith('image') ? (
                                                                    <img src={asset.path} alt={asset.originalName} />
                                                                ) : (
                                                                    <video controls>
                                                                        <source src={asset.path} type={asset.type} />
                                                                        您的浏览器不支持视频播放
                                                                    </video>
                                                                )}
                                                            </div>
                                                            <div className="asset-info">
                                                                <div className="asset-name">{asset.originalName}</div>
                                                                <div>{asset.type}</div>
                                                                <div>{(asset.size / 1024 / 1024).toFixed(2)}MB</div>
                                                            </div>
                                                        </div>
                                                    ))}
                                            </div>
                                        </div>
                                    </>
                                )}
                            </div>
                        </div>
                    </div>

                    {/* 认证模态框 */}
                    <div className="modal auth-modal" style={{ display: isAuthModalOpen ? 'flex' : 'none' }}>
                        <div className="modal-content">
                            <div className="modal-header">
                                <h2 className="modal-title">用户认证</h2>
                                <span className="close" onClick={closeAuthModal}>&times;</span>
                            </div>
                            <div className="modal-body">
                                <div className="tab-container">
                                    <div 
                                        className={`tab ${activeTab === 'login' ? 'active' : ''}`}
                                        onClick={() => switchTab('login')}
                                    >
                                        登录
                                    </div>
                                    <div 
                                        className={`tab ${activeTab === 'register' ? 'active' : ''}`}
                                        onClick={() => switchTab('register')}
                                    >
                                        注册
                                    </div>
                                </div>

                                {/* 登录表单 */}
                                <div className={`tab-content ${activeTab === 'login' ? 'active' : ''}`}>
                                    <form onSubmit={handleLogin}>
                                        <div className="form-group">
                                            <label className="form-label">邮箱</label>
                                            <input 
                                                type="email" 
                                                className="form-input"
                                                value={loginForm.email}
                                                onChange={(e) => setLoginForm({ ...loginForm, email: e.target.value })}
                                                required
                                            />
                                        </div>
                                        <div className="form-group">
                                            <label className="form-label">密码</label>
                                            <input 
                                                type="password" 
                                                className="form-input"
                                                value={loginForm.password}
                                                onChange={(e) => setLoginForm({ ...loginForm, password: e.target.value })}
                                                required
                                            />
                                        </div>
                                        {error && <p className="error-message">{error}</p>}
                                        {success && <p className="success-message">{success}</p>}
                                        <button type="submit" className="btn" disabled={isLoading}>
                                            {isLoading ? (
                                                <>
                                                    <div className="spinner"></div>
                                                    登录中...
                                                </>
                                            ) : (
                                                '登录'
                                            )}
                                        </button>
                                    </form>
                                </div>

                                {/* 注册表单 */}
                                <div className={`tab-content ${activeTab === 'register' ? 'active' : ''}`}>
                                    <form onSubmit={handleRegister}>
                                        <div className="form-group">
                                            <label className="form-label">用户名</label>
                                            <input 
                                                type="text" 
                                                className="form-input"
                                                value={registerForm.username}
                                                onChange={(e) => setRegisterForm({ ...registerForm, username: e.target.value })}
                                                required
                                            />
                                        </div>
                                        <div className="form-group">
                                            <label className="form-label">邮箱</label>
                                            <input 
                                                type="email" 
                                                className="form-input"
                                                value={registerForm.email}
                                                onChange={(e) => setRegisterForm({ ...registerForm, email: e.target.value })}
                                                required
                                            />
                                        </div>
                                        <div className="form-group">
                                            <label className="form-label">密码</label>
                                            <input 
                                                type="password" 
                                                className="form-input"
                                                value={registerForm.password}
                                                onChange={(e) => setRegisterForm({ ...registerForm, password: e.target.value })}
                                                required
                                                minLength={6}
                                            />
                                        </div>
                                        {error && <p className="error-message">{error}</p>}
                                        {success && <p className="success-message">{success}</p>}
                                        <button type="submit" className="btn" disabled={isLoading}>
                                            {isLoading ? (
                                                <>
                                                    <div className="spinner"></div>
                                                    注册中...
                                                </>
                                            ) : (
                                                '注册'
                                            )}
                                        </button>
                                    </form>
                                </div>
                            </div>
                        </div>
                    </div>

                    {/* 页脚 */}
                    <footer>
                        <div className="footer-content">
                            <h3 className="footer-title">非遗文化档案库</h3>
                            <p className="footer-text">保护非遗文化，传承民族精神</p>
                            <p className="footer-text">© 2024 非遗文化档案库 版权所有</p>
                        </div>
                    </footer>
                </div>
            );
        }

        ReactDOM.createRoot(document.getElementById('root')).render(
            <React.StrictMode>
                <App />
            </React.StrictMode>
        );
    </script>
</body>
</html>
