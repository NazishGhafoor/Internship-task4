<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Secure Login System</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            width: 100%;
            max-width: 400px;
        }
        
        .auth-card {
            background: white;
            border-radius: 15px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            overflow: hidden;
            transition: transform 0.3s ease;
        }
        
        .auth-card:hover {
            transform: translateY(-5px);
        }
        
        .card-header {
            background: #2d3748;
            color: white;
            padding: 25px;
            text-align: center;
        }
        
        .card-header h1 {
            font-size: 1.8rem;
            margin-bottom: 5px;
        }
        
        .card-header p {
            opacity: 0.8;
            font-size: 0.9rem;
        }
        
        .card-body {
            padding: 30px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: #4a5568;
        }
        
        .input-group {
            position: relative;
        }
        
        input {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }
        
        input:focus {
            border-color: #667eea;
            outline: none;
        }
        
        .password-toggle {
            position: absolute;
            right: 15px;
            top: 50%;
            transform: translateY(-50%);
            background: none;
            border: none;
            color: #a0aec0;
            cursor: pointer;
        }
        
        .error-message {
            color: #e53e3e;
            font-size: 0.85rem;
            margin-top: 5px;
            display: none;
        }
        
        .btn {
            width: 100%;
            padding: 12px;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .btn:hover {
            background: #5a6fd8;
        }
        
        .btn-secondary {
            background: #718096;
        }
        
        .btn-secondary:hover {
            background: #636f83;
        }
        
        .auth-switch {
            text-align: center;
            margin-top: 20px;
            font-size: 0.9rem;
            color: #718096;
        }
        
        .auth-switch a {
            color: #667eea;
            text-decoration: none;
            font-weight: 600;
            cursor: pointer;
        }
        
        .auth-switch a:hover {
            text-decoration: underline;
        }
        
        .dashboard {
            display: none;
            background: white;
            border-radius: 15px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            overflow: hidden;
        }
        
        .dashboard-header {
            background: #2d3748;
            color: white;
            padding: 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .dashboard-body {
            padding: 30px;
        }
        
        .user-info {
            background: #f7fafc;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 25px;
        }
        
        .user-info h3 {
            color: #2d3748;
            margin-bottom: 15px;
        }
        
        .info-item {
            display: flex;
            margin-bottom: 10px;
        }
        
        .info-label {
            font-weight: 600;
            width: 120px;
            color: #4a5568;
        }
        
        .info-value {
            color: #2d3748;
        }
        
        .logout-btn {
            background: #e53e3e;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: background 0.3s;
        }
        
        .logout-btn:hover {
            background: #c53030;
        }
        
        .security-notice {
            background: #fed7d7;
            border: 1px solid #feb2b2;
            border-radius: 8px;
            padding: 15px;
            margin-top: 20px;
            color: #742a2a;
            font-size: 0.9rem;
        }
        
        .success-message {
            background: #c6f6d5;
            border: 1px solid #9ae6b4;
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 20px;
            color: #22543d;
            display: none;
        }
        
        .password-strength {
            height: 5px;
            background: #e2e8f0;
            border-radius: 5px;
            margin-top: 5px;
            overflow: hidden;
        }
        
        .password-strength-bar {
            height: 100%;
            width: 0%;
            transition: width 0.3s, background 0.3s;
        }
        
        .password-requirements {
            font-size: 0.8rem;
            color: #718096;
            margin-top: 5px;
        }
        
        @media (max-width: 480px) {
            .container {
                max-width: 100%;
            }
            
            .card-body {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Login Form -->
        <div class="auth-card" id="loginCard">
            <div class="card-header">
                <h1><i class="fas fa-lock"></i> Welcome Back</h1>
                <p>Sign in to your account</p>
            </div>
            <div class="card-body">
                <div class="success-message" id="registrationSuccess">
                    Registration successful! Please log in.
                </div>
                <form id="loginForm">
                    <div class="form-group">
                        <label for="loginEmail">Email Address</label>
                        <div class="input-group">
                            <input type="email" id="loginEmail" placeholder="Enter your email" required>
                        </div>
                        <div class="error-message" id="loginEmailError">Please enter a valid email address</div>
                    </div>
                    
                    <div class="form-group">
                        <label for="loginPassword">Password</label>
                        <div class="input-group">
                            <input type="password" id="loginPassword" placeholder="Enter your password" required>
                            <button type="button" class="password-toggle" id="loginPasswordToggle">
                                <i class="fas fa-eye"></i>
                            </button>
                        </div>
                        <div class="error-message" id="loginPasswordError">Please enter your password</div>
                    </div>
                    
                    <button type="submit" class="btn" id="loginBtn">Sign In</button>
                </form>
                
                <div class="auth-switch">
                    Don't have an account? <a id="showRegister">Register here</a>
                </div>
            </div>
        </div>
        
        <!-- Registration Form -->
        <div class="auth-card" id="registerCard" style="display: none;">
            <div class="card-header">
                <h1><i class="fas fa-user-plus"></i> Create Account</h1>
                <p>Sign up for a new account</p>
            </div>
            <div class="card-body">
                <form id="registerForm">
                    <div class="form-group">
                        <label for="registerName">Full Name</label>
                        <div class="input-group">
                            <input type="text" id="registerName" placeholder="Enter your full name" required>
                        </div>
                        <div class="error-message" id="registerNameError">Please enter your full name</div>
                    </div>
                    
                    <div class="form-group">
                        <label for="registerEmail">Email Address</label>
                        <div class="input-group">
                            <input type="email" id="registerEmail" placeholder="Enter your email" required>
                        </div>
                        <div class="error-message" id="registerEmailError">Please enter a valid email address</div>
                    </div>
                    
                    <div class="form-group">
                        <label for="registerPassword">Password</label>
                        <div class="input-group">
                            <input type="password" id="registerPassword" placeholder="Create a password" required>
                            <button type="button" class="password-toggle" id="registerPasswordToggle">
                                <i class="fas fa-eye"></i>
                            </button>
                        </div>
                        <div class="password-strength">
                            <div class="password-strength-bar" id="passwordStrengthBar"></div>
                        </div>
                        <div class="password-requirements">
                            Password must be at least 8 characters with uppercase, lowercase, number, and special character
                        </div>
                        <div class="error-message" id="registerPasswordError">Please enter a valid password</div>
                    </div>
                    
                    <div class="form-group">
                        <label for="registerConfirmPassword">Confirm Password</label>
                        <div class="input-group">
                            <input type="password" id="registerConfirmPassword" placeholder="Confirm your password" required>
                            <button type="button" class="password-toggle" id="registerConfirmPasswordToggle">
                                <i class="fas fa-eye"></i>
                            </button>
                        </div>
                        <div class="error-message" id="registerConfirmPasswordError">Passwords do not match</div>
                    </div>
                    
                    <button type="submit" class="btn" id="registerBtn">Create Account</button>
                </form>
                
                <div class="auth-switch">
                    Already have an account? <a id="showLogin">Sign in here</a>
                </div>
            </div>
        </div>
        
        <!-- Dashboard -->
        <div class="dashboard" id="dashboard">
            <div class="dashboard-header">
                <div>
                    <h1><i class="fas fa-tachometer-alt"></i> Dashboard</h1>
                    <p>Welcome to your secure area</p>
                </div>
                <button class="logout-btn" id="logoutBtn">
                    <i class="fas fa-sign-out-alt"></i> Logout
                </button>
            </div>
            <div class="dashboard-body">
                <div class="user-info">
                    <h3><i class="fas fa-user-circle"></i> User Information</h3>
                    <div class="info-item">
                        <div class="info-label">Name:</div>
                        <div class="info-value" id="dashboardUserName">-</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Email:</div>
                        <div class="info-value" id="dashboardUserEmail">-</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Last Login:</div>
                        <div class="info-value" id="dashboardLastLogin">-</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Account Created:</div>
                        <div class="info-value" id="dashboardAccountCreated">-</div>
                    </div>
                </div>
                
                <div class="security-notice">
                    <i class="fas fa-shield-alt"></i> 
                    <strong>Security Notice:</strong> Always log out when you're done, especially on shared devices.
                </div>
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
          
            const loginCard = document.getElementById('loginCard');
            const registerCard = document.getElementById('registerCard');
            const dashboard = document.getElementById('dashboard');
            const showRegister = document.getElementById('showRegister');
            const showLogin = document.getElementById('showLogin');
            const loginForm = document.getElementById('loginForm');
            const registerForm = document.getElementById('registerForm');
            const logoutBtn = document.getElementById('logoutBtn');
            const registrationSuccess = document.getElementById('registrationSuccess');
            
            const loginPasswordToggle = document.getElementById('loginPasswordToggle');
            const registerPasswordToggle = document.getElementById('registerPasswordToggle');
            const registerConfirmPasswordToggle = document.getElementById('registerConfirmPasswordToggle');
            
            const passwordStrengthBar = document.getElementById('passwordStrengthBar');
            const registerPassword = document.getElementById('registerPassword');
            
            let users = JSON.parse(localStorage.getItem('users')) || [];
            let currentUser = JSON.parse(localStorage.getItem('currentUser')) || null;
            
            function init() {
                if (currentUser) {
                    showDashboard();
                } else {
                    showLoginForm();
                }
                
                showRegister.addEventListener('click', showRegistrationForm);
                showLogin.addEventListener('click', showLoginForm);
                loginForm.addEventListener('submit', handleLogin);
                registerForm.addEventListener('submit', handleRegistration);
                logoutBtn.addEventListener('click', handleLogout);
                
                loginPasswordToggle.addEventListener('click', () => togglePassword('loginPassword', loginPasswordToggle));
                registerPasswordToggle.addEventListener('click', () => togglePassword('registerPassword', registerPasswordToggle));
                registerConfirmPasswordToggle.addEventListener('click', () => togglePassword('registerConfirmPassword', registerConfirmPasswordToggle));
                
                registerPassword.addEventListener('input', updatePasswordStrength);
                
                if (localStorage.getItem('showRegistrationSuccess') === 'true') {
                    registrationSuccess.style.display = 'block';
                    localStorage.removeItem('showRegistrationSuccess');
                }
            }
         
            function showRegistrationForm() {
                loginCard.style.display = 'none';
                registerCard.style.display = 'block';
                dashboard.style.display = 'none';
                registrationSuccess.style.display = 'none';
            }
          
            function showLoginForm() {
                registerCard.style.display = 'none';
                loginCard.style.display = 'block';
                dashboard.style.display = 'none';
                registrationSuccess.style.display = 'none';
                
                loginForm.reset();
                resetErrors('login');
            }
            
            function showDashboard() {
                loginCard.style.display = 'none';
                registerCard.style.display = 'none';
                dashboard.style.display = 'block';
                
                document.getElementById('dashboardUserName').textContent = currentUser.name;
                document.getElementById('dashboardUserEmail').textContent = currentUser.email;
                document.getElementById('dashboardLastLogin').textContent = new Date().toLocaleString();
                document.getElementById('dashboardAccountCreated').textContent = new Date(currentUser.createdAt).toLocaleString();
            }
           
            function handleLogin(e) {
                e.preventDefault();
                
                const email = document.getElementById('loginEmail').value;
                const password = document.getElementById('loginPassword').value;
                
                resetErrors('login');
      
                let isValid = true;
                
                if (!validateEmail(email)) {
                    document.getElementById('loginEmailError').style.display = 'block';
                    isValid = false;
                }
                
                if (password.length < 1) {
                    document.getElementById('loginPasswordError').style.display = 'block';
                    isValid = false;
                }
                
                if (!isValid) return;
                
                const user = users.find(u => u.email === email && u.password === password);
                
                if (user) {
                    currentUser = {
                        ...user,
                        lastLogin: new Date().toISOString()
                    };
                 
                    const userIndex = users.findIndex(u => u.email === email);
                    if (userIndex !== -1) {
                        users[userIndex].lastLogin = new Date().toISOString();
                        localStorage.setItem('users', JSON.stringify(users));
                    }
                    
                    localStorage.setItem('currentUser', JSON.stringify(currentUser));
                    showDashboard();
                } else {
                    alert('Invalid email or password. Please try again.');
                }
            }
            
            function handleRegistration(e) {
                e.preventDefault();
                
                const name = document.getElementById('registerName').value;
                const email = document.getElementById('registerEmail').value;
                const password = document.getElementById('registerPassword').value;
                const confirmPassword = document.getElementById('registerConfirmPassword').value;
                
                resetErrors('register');
       
                let isValid = true;
                
                if (name.length < 1) {
                    document.getElementById('registerNameError').style.display = 'block';
                    isValid = false;
                }
                
                if (!validateEmail(email)) {
                    document.getElementById('registerEmailError').style.display = 'block';
                    isValid = false;
                }
                
                if (!validatePassword(password)) {
                    document.getElementById('registerPasswordError').style.display = 'block';
                    isValid = false;
                }
                
                if (password !== confirmPassword) {
                    document.getElementById('registerConfirmPasswordError').style.display = 'block';
                    isValid = false;
                }
                
                if (users.find(u => u.email === email)) {
                    alert('An account with this email already exists. Please use a different email or log in.');
                    isValid = false;
                }
                
                if (!isValid) return;
                
                const newUser = {
                    id: generateId(),
                    name: name,
                    email: email,
                    password: password,
                    createdAt: new Date().toISOString(),
                    lastLogin: null
                };
                
                users.push(newUser);
                localStorage.setItem('users', JSON.stringify(users));
                localStorage.setItem('showRegistrationSuccess', 'true');
               
                showLoginForm();
            }
            
            function handleLogout() {
                currentUser = null;
                localStorage.removeItem('currentUser');
                showLoginForm();
                
                loginForm.reset();
                registerForm.reset();
                resetErrors('login');
                resetErrors('register');
            }
           
            function togglePassword(inputId, toggleBtn) {
                const input = document.getElementById(inputId);
                const icon = toggleBtn.querySelector('i');
                
                if (input.type === 'password') {
                    input.type = 'text';
                    icon.classList.remove('fa-eye');
                    icon.classList.add('fa-eye-slash');
                } else {
                    input.type = 'password';
                    icon.classList.remove('fa-eye-slash');
                    icon.classList.add('fa-eye');
                }
            }
            
            function updatePasswordStrength() {
                const password = registerPassword.value;
                let strength = 0;
                
                if (password.length >= 8) strength += 25;
                if (/[A-Z]/.test(password)) strength += 25;
                if (/[a-z]/.test(password)) strength += 25;
                if (/[0-9]/.test(password)) strength += 15;
                if (/[^A-Za-z0-9]/.test(password)) strength += 10;
                
                passwordStrengthBar.style.width = `${strength}%`;
                
                if (strength < 50) {
                    passwordStrengthBar.style.background = '#e53e3e';
                } else if (strength < 80) {
                    passwordStrengthBar.style.background = '#ed8936';
                } else {
                    passwordStrengthBar.style.background = '#38a169';
                }
            }
            
            function resetErrors(formType) {
                const errorElements = document.querySelectorAll(`#${formType}Card .error-message`);
                errorElements.forEach(el => {
                    el.style.display = 'none';
                });
            }
            
            function validateEmail(email) {
                const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
                return re.test(email);
            }
            
            function validatePassword(password) {
                const re = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
                return re.test(password);
            }
            
            function generateId() {
                return '_' + Math.random().toString(36).substr(2, 9);
            }
           
            init();
        });
    </script>
</body>
</html>
