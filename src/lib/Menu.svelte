<script>
  import { createEventDispatcher } from 'svelte';
  
  const dispatch = createEventDispatcher();
  
  // Props
  export let cartItemCount = 0;
  
  // Estado del menú móvil
  let mobileMenuOpen = false;
  
  function toggleMobileMenu() {
    mobileMenuOpen = !mobileMenuOpen;
  }
  
  function handleCartClick() {
    dispatch('cart-clicked');
  }
  
  function handleLoginClick() {
    dispatch('login-clicked');
  }
  
  function handleRegisterClick() {
    dispatch('register-clicked');
  }
  
  function handleUserProfileClick() {
    dispatch('user-profile-clicked');
  }
</script>

<nav class="navbar">
  <div class="nav-container">
    <!-- Logo -->
    <div class="nav-logo">
      <h2>TiendaOnline</h2>
    </div>
    
    <!-- Links de navegación principales -->
    <div class="nav-links" class:mobile-open={mobileMenuOpen}>
      <a href="#productos" class="nav-link">Productos</a>
      <a href="#categorias" class="nav-link">Categorías</a>
      <a href="#ofertas" class="nav-link">Ofertas</a>
      <a href="#contacto" class="nav-link">Contacto</a>
    </div>
    
    <!-- Botones de acción -->
    <div class="nav-actions">
      <!-- Carrito de compras -->
      <button class="cart-btn" on:click={handleCartClick}>
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M3 3H5L5.4 5M7 13H17L21 5H5.4M7 13L5.4 5M7 13L4.7 15.3C4.3 15.7 4.6 16.5 5.1 16.5H17M17 13V17C17 18.1 16.1 19 15 19H9C7.9 19 7 18.1 7 17V13M9 21C9.6 21 10 21.4 10 22S9.6 23 9 23 8 22.6 8 22 8.4 21 9 21ZM20 21C20.6 21 21 21.4 21 22S20.6 23 20 23 19 22.6 19 22 19.4 21 20 21Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        {#if cartItemCount > 0}
          <span class="cart-count">{cartItemCount}</span>
        {/if}
      </button>
      
      <!-- Botones de autenticación -->
      <button class="auth-btn login-btn" on:click={handleLoginClick}>
        Iniciar Sesión
      </button>
      
      <button class="auth-btn register-btn" on:click={handleRegisterClick}>
        Registrarse
      </button>
      
      <!-- Botón de perfil de usuario -->
      <button class="user-btn" on:click={handleUserProfileClick}>
       usuarios
      </button>
    </div>
    
    <!-- Botón menú hamburguesa para móvil 
    <button class="mobile-menu-btn" on:click={toggleMobileMenu}>
      <span class="hamburger-line" class:active={mobileMenuOpen}></span>
      <span class="hamburger-line" class:active={mobileMenuOpen}></span>
      <span class="hamburger-line" class:active={mobileMenuOpen}></span>
    </button> -->
  </div>
</nav>

<style>
  .navbar {
    background: #ffffff;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    position: sticky;
    top: 0;
    z-index: 1000;
    border-bottom: 1px solid #e5e7eb;
  }
  
  .nav-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 70px;
  }
  
  .nav-logo h2 {
    color: #1f2937;
    margin: 0;
    font-size: 1.8rem;
    font-weight: 700;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  .nav-links {
    display: flex;
    gap: 2rem;
    align-items: center;
  }
  
  .nav-link {
    text-decoration: none;
    color: #4b5563;
    font-weight: 500;
    font-size: 1rem;
    transition: all 0.3s ease;
    position: relative;
    padding: 0.5rem 0;
  }
  
  .nav-link:hover {
    color: #667eea;
  }
  
  .nav-link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    transition: width 0.3s ease;
  }
  
  .nav-link:hover::after {
    width: 100%;
  }
  
  .nav-actions {
    display: flex;
    align-items: center;
    gap: 1rem;
  }
  
  .cart-btn {
    position: relative;
    background: #f3f4f6;
    border: none;
    padding: 0.75rem;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.3s ease;
    color: #4b5563;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .cart-btn:hover {
    background: #e5e7eb;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }
  
  .cart-count {
    position: absolute;
    top: -8px;
    right: -8px;
    background: #ef4444;
    color: white;
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.25rem 0.5rem;
    border-radius: 50px;
    min-width: 20px;
    text-align: center;
    line-height: 1;
  }
  
  .auth-btn {
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 0.9rem;
  }
  
  .login-btn {
    background: transparent;
    color: #4b5563;
    border: 2px solid #e5e7eb;
  }
  
  .login-btn:hover {
    background: #f9fafb;
    border-color: #667eea;
    color: #667eea;
    transform: translateY(-2px);
  }
  
  .register-btn {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: 2px solid transparent;
  }
  
  .register-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 20px rgba(102, 126, 234, 0.4);
  }
  
  .user-btn {
    background: #f3f4f6;
    border: none;
    padding: 0.75rem;
    border-radius: 50%;
    cursor: pointer;
    transition: all 0.3s ease;
    color: #4b5563;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .user-btn:hover {
    background: #e5e7eb;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }
  
  /*.mobile-menu-btn {
    display: none;
    flex-direction: column;
    background: none;
    border: none;
    cursor: pointer;
    padding: 0.5rem;
    gap: 4px;
  }
  
  .hamburger-line {
    width: 25px;
    height: 3px;
    background: #4b5563;
    transition: all 0.3s ease;
    border-radius: 2px;
  }
  
  .hamburger-line.active:nth-child(1) {
    transform: rotate(45deg) translate(5px, 5px);
  }
  
  .hamburger-line.active:nth-child(2) {
    opacity: 0;
  }
  
  .hamburger-line.active:nth-child(3) {
    transform: rotate(-45deg) translate(7px, -6px);
  }
  
  /* Responsive Design */
  @media (max-width: 768px) {
    .nav-links {
      position: fixed;
      top: 70px;
      left: 0;
      width: 100%;
      background: white;
      flex-direction: column;
      padding: 2rem 0;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
      transform: translateY(-100%);
      opacity: 0;
      visibility: hidden;
      transition: all 0.3s ease;
    }
    
    .nav-links.mobile-open {
      transform: translateY(0);
      opacity: 1;
      visibility: visible;
    }
    
    /*.mobile-menu-btn {
      display: flex;
    }*/
    
    .nav-actions {
      gap: 0.5rem;
    }
    
    .auth-btn {
      padding: 0.5rem 1rem;
      font-size: 0.8rem;
    }
    
    .nav-logo h2 {
      font-size: 1.5rem;
    }
  }
  
  @media (max-width: 640px) {
    .nav-container {
      padding: 0 0.5rem;
    }
    
    .auth-btn {
      display: none;
    }
    
    .nav-actions {
      gap: 0.5rem;
    }
  }
</style>