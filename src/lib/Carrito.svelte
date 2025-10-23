<script>
  import { onMount, onDestroy } from 'svelte';
  
  // Props callback functions
  export let onCartUpdated = (data) => {};
  export let onCheckout = (data) => {};
  
  let cartItems = [];
  let isOpen = false;
  let loading = false;

  // Declaraciones reactivas para cálculos automáticos
  $: totalItems = cartItems.reduce((total, item) => total + item.quantity, 0);
  $: subtotal = cartItems.reduce((total, item) => total + (item.price * item.quantity), 0);
  $: taxes = subtotal * 0.21;
  $: total = subtotal + taxes;
  
  // Función para cargar el carrito desde localStorage
  function loadCartFromStorage() {
    if (typeof localStorage !== 'undefined') {
      const savedCart = localStorage.getItem('shopping-cart');
      if (savedCart) {
        try {
          cartItems = JSON.parse(savedCart);
        } catch (error) {
          console.error('Error parsing cart from localStorage:', error);
          cartItems = [];
        }
      }
    }
  }
  
  // Función para guardar el carrito en localStorage
  function saveCartToStorage() {
    if (typeof localStorage !== 'undefined') {
      localStorage.setItem('shopping-cart', JSON.stringify(cartItems));
    }
  }
  
  // Función para agregar producto al carrito
  export function addProduct(product) {
    console.log('Producto recibido en carrito:', product);
    const existingItemIndex = cartItems.findIndex(item => item.id === product.id);
    
    if (existingItemIndex > -1) {
      // Si el producto ya existe, incrementar cantidad
      cartItems[existingItemIndex].quantity += 1;
      console.log('Cantidad incrementada para producto existente');
    } else {
      // Si es nuevo, agregarlo con cantidad 1
      cartItems = [...cartItems, { ...product, quantity: 1 }];
      console.log('Nuevo producto agregado al carrito');
    }
    
    saveCartToStorage();
    onCartUpdated({ items: cartItems, count: getTotalItems() });
    console.log('Carrito actualizado, total items:', getTotalItems());
  }
  
  // Función para remover producto del carrito
  function removeProduct(productId) {
    cartItems = cartItems.filter(item => item.id !== productId);
    saveCartToStorage();
    onCartUpdated({ items: cartItems, count: getTotalItems() });
  }
  
  // Función para actualizar cantidad
  function updateQuantity(productId, newQuantity) {
    if (newQuantity <= 0) {
      removeProduct(productId);
      return;
    }
    
    const itemIndex = cartItems.findIndex(item => item.id === productId);
    if (itemIndex > -1) {
      cartItems[itemIndex].quantity = newQuantity;
      cartItems = [...cartItems]; // Trigger reactividad
      saveCartToStorage();
      onCartUpdated({ items: cartItems, count: getTotalItems() });
      console.log('Cantidad actualizada. Nuevo total:', getTotal());
    }
  }
  
  // Función para vaciar carrito
  function clearCart() {
    cartItems = [];
    saveCartToStorage();
    onCartUpdated({ items: cartItems, count: getTotalItems() });
  }
  
  // Función para obtener total de items (ahora usa la variable reactiva)
  function getTotalItems() {
    return totalItems;
  }
  
  // Función para calcular subtotal (ahora usa la variable reactiva)
  function getSubtotal() {
    return subtotal;
  }
  
  // Función para calcular impuestos (ahora usa la variable reactiva)
  function getTaxes() {
    return taxes;
  }
  
  // Función para calcular total (ahora usa la variable reactiva)
  function getTotal() {
    return total;
  }
  
  // Función para formatear precio
  function formatPrice(price) {
    return new Intl.NumberFormat('es-ES', {
      style: 'currency',
      currency: 'USD'
    }).format(price);
  }
  
  // Función para abrir/cerrar carrito
  export function toggleCart() {
    isOpen = !isOpen;
    if (isOpen) {
      // Agregar listener para cerrar con Escape
      document.addEventListener('keydown', handleDocumentKeydown);
    } else {
      // Remover listener
      document.removeEventListener('keydown', handleDocumentKeydown);
    }
  }
  
  // Función para cerrar carrito
  function closeCart() {
    isOpen = false;
    document.removeEventListener('keydown', handleDocumentKeydown);
  }
  
  // Función para manejar eventos de teclado del overlay
  function handleKeydown(event) {
    if (event.key === 'Escape' || event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      closeCart();
    }
  }
  
  // Función para manejar eventos de teclado del documento
  function handleDocumentKeydown(event) {
    if (event.key === 'Escape' && isOpen) {
      closeCart();
    }
  }
  
  // Función para proceder al checkout
  function proceedToCheckout() {
    if (cartItems.length === 0) return;
    
    onCheckout({ 
      items: cartItems, 
      total: getTotal(),
      subtotal: getSubtotal(),
      taxes: getTaxes()
    });
  }
  
  onMount(() => {
    loadCartFromStorage();
    onCartUpdated({ items: cartItems, count: getTotalItems() });
  });
  
  onDestroy(() => {
    // Limpiar event listeners al destruir el componente
    document.removeEventListener('keydown', handleDocumentKeydown);
  });
</script>

<!-- Overlay del carrito -->
{#if isOpen}
  <div 
    class="cart-overlay" 
    role="button"
    tabindex="0"
    on:click={closeCart}
    on:keydown={handleKeydown}
    aria-label="Cerrar carrito de compras"
  ></div>
{/if}

<!-- Panel del carrito -->
<div class="cart-panel" class:open={isOpen}>
  <div class="cart-header">
    <h2>Carrito de Compras</h2>
    <button 
      class="close-btn" 
      on:click={closeCart}
      aria-label="Cerrar carrito de compras"
      title="Cerrar carrito"
    >
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M18 6L6 18M6 6l12 12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      </svg>
      <span class="sr-only">Cerrar</span>
    </button>
  </div>
  
  <div class="cart-content">
    {#if cartItems.length === 0}
      <div class="empty-cart">
        <svg width="80" height="80" viewBox="0 0 24 24" fill="none" class="empty-cart-icon">
          <path d="M3 3H5L5.4 5M7 13H17L21 5H5.4M7 13L5.4 5M7 13L4.7 15.3C4.3 15.7 4.6 16.5 5.1 16.5H17" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        <h3>Tu carrito está vacío</h3>
        <p>Agrega algunos productos para comenzar</p>
        <button class="continue-shopping-btn" on:click={closeCart}>
          Continuar comprando
        </button>
      </div>
    {:else}
      <!-- Lista de productos -->
      <div class="cart-items">
        {#each cartItems as item (item.id)}
          <div class="cart-item">
            <div class="item-image">
              <img src={item.image} alt={item.title} />
            </div>
            
            <div class="item-details">
              <h4 class="item-title">{item.title}</h4>
              <p class="item-category">{item.category}</p>
              <div class="item-price">{formatPrice(item.price)}</div>
            </div>
            
            <div class="item-controls">
              <div class="quantity-controls">
                <button 
                  class="quantity-btn" 
                  on:click={() => updateQuantity(item.id, item.quantity - 1)}
                >
                  -
                </button>
                <span class="quantity">{item.quantity}</span>
                <button 
                  class="quantity-btn" 
                  on:click={() => updateQuantity(item.id, item.quantity + 1)}
                >
                  +
                </button>
              </div>
              
              <button 
                class="remove-btn" 
                on:click={() => removeProduct(item.id)}
                title="Eliminar producto"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
                  <path d="M3 6h18M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                </svg>
              </button>
            </div>
            
            <div class="item-total">
              {formatPrice(item.price * item.quantity)}
            </div>
          </div>
        {/each}
      </div>
      
      <!-- Resumen del carrito -->
      <div class="cart-summary">
        <div class="summary-row">
          <span>Subtotal ({totalItems} items):</span>
          <span>{formatPrice(subtotal)}</span>
        </div>
        <div class="summary-row">
          <span>Impuestos (21%):</span>
          <span>{formatPrice(taxes)}</span>
        </div>
        <div class="summary-row total-row">
          <span>Total:</span>
          <span>{formatPrice(total)}</span>
        </div>
      </div>
      
      <!-- Acciones del carrito -->
      <div class="cart-actions">
        <button class="clear-cart-btn" on:click={clearCart}>
          Vaciar carrito
        </button>
        <button class="checkout-btn" on:click={proceedToCheckout}>
          Proceder al pago
        </button>
      </div>
    {/if}
  </div>
</div>

<style>
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
  }
  
  .cart-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    z-index: 998;
    backdrop-filter: blur(2px);
  }
  
  .cart-panel {
    position: fixed;
    top: 0;
    right: 0;
    width: 450px;
    height: 100vh;
    background: white;
    box-shadow: -4px 0 20px rgba(0, 0, 0, 0.15);
    z-index: 999;
    transform: translateX(100%);
    transition: transform 0.3s ease;
    display: flex;
    flex-direction: column;
  }
  
  .cart-panel.open {
    transform: translateX(0);
  }
  
  .cart-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.5rem;
    border-bottom: 1px solid #e5e7eb;
    background: #f9fafb;
  }
  
  .cart-header h2 {
    margin: 0;
    font-size: 1.5rem;
    font-weight: 700;
    color: #1f2937;
  }
  
  .close-btn {
    background: none;
    border: none;
    cursor: pointer;
    padding: 0.5rem;
    border-radius: 8px;
    color: #6b7280;
    transition: all 0.3s ease;
  }
  
  .close-btn:hover {
    background: #e5e7eb;
    color: #1f2937;
  }
  
  .cart-content {
    flex: 1;
    overflow-y: auto;
    padding: 1rem;
  }
  
  .empty-cart {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 3rem 1rem;
    color: #6b7280;
  }
  
  .empty-cart-icon {
    margin-bottom: 1rem;
    color: #d1d5db;
  }
  
  .empty-cart h3 {
    margin-bottom: 0.5rem;
    color: #1f2937;
  }
  
  .empty-cart p {
    margin-bottom: 2rem;
  }
  
  .continue-shopping-btn {
    padding: 0.75rem 1.5rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.3s ease;
  }
  
  .continue-shopping-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
  }
  
  .cart-item {
    display: grid;
    grid-template-columns: 80px 1fr auto auto;
    gap: 1rem;
    padding: 1rem;
    background: #f9fafb;
    border-radius: 12px;
    margin-bottom: 1rem;
    border: 1px solid #e5e7eb;
  }
  
  .item-image {
    width: 80px;
    height: 80px;
    background: white;
    border-radius: 8px;
    overflow: hidden;
    border: 1px solid #e5e7eb;
  }
  
  .item-image img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    padding: 0.5rem;
  }
  
  .item-details {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  
  .item-title {
    font-size: 0.9rem;
    font-weight: 600;
    color: #1f2937;
    margin: 0 0 0.25rem 0;
    line-height: 1.3;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  
  .item-category {
    font-size: 0.75rem;
    color: #6b7280;
    margin: 0 0 0.5rem 0;
    text-transform: capitalize;
  }
  
  .item-price {
    font-size: 0.9rem;
    font-weight: 600;
    color: #059669;
  }
  
  .item-controls {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }
  
  .quantity-controls {
    display: flex;
    align-items: center;
    background: white;
    border: 1px solid #e5e7eb;
    border-radius: 6px;
    overflow: hidden;
  }
  
  .quantity-btn {
    width: 30px;
    height: 30px;
    background: none;
    border: none;
    cursor: pointer;
    font-weight: 600;
    color: #6b7280;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .quantity-btn:hover {
    background: #f3f4f6;
    color: #1f2937;
  }
  
  .quantity {
    width: 35px;
    text-align: center;
    font-weight: 600;
    font-size: 0.9rem;
    border-left: 1px solid #e5e7eb;
    border-right: 1px solid #e5e7eb;
    padding: 0.25rem 0;
  }
  
  .remove-btn {
    background: #fee2e2;
    border: 1px solid #fecaca;
    color: #dc2626;
    padding: 0.5rem;
    border-radius: 6px;
    cursor: pointer;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .remove-btn:hover {
    background: #fecaca;
    border-color: #f87171;
  }
  
  .item-total {
    display: flex;
    align-items: center;
    font-weight: 700;
    color: #1f2937;
    font-size: 1rem;
  }
  
  .cart-summary {
    background: #f9fafb;
    padding: 1.5rem;
    border-radius: 12px;
    margin: 1rem 0;
    border: 1px solid #e5e7eb;
  }
  
  .summary-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.75rem;
    font-size: 0.95rem;
  }
  
  .summary-row:last-child {
    margin-bottom: 0;
  }
  
  .total-row {
    border-top: 1px solid #e5e7eb;
    padding-top: 0.75rem;
    font-weight: 700;
    font-size: 1.1rem;
    color: #1f2937;
  }
  
  .cart-actions {
    display: flex;
    gap: 1rem;
    padding: 1rem;
    border-top: 1px solid #e5e7eb;
    background: #f9fafb;
  }
  
  .clear-cart-btn {
    flex: 1;
    padding: 0.75rem;
    background: white;
    color: #6b7280;
    border: 2px solid #e5e7eb;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.3s ease;
  }
  
  .clear-cart-btn:hover {
    border-color: #dc2626;
    color: #dc2626;
    background: #fef2f2;
  }
  
  .checkout-btn {
    flex: 2;
    padding: 0.75rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.3s ease;
  }
  
  .checkout-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
  }
  
  /* Responsive Design */
  @media (max-width: 768px) {
    .cart-panel {
      width: 100%;
      max-width: 100vw;
    }
    
    .cart-item {
      grid-template-columns: 60px 1fr auto;
      grid-template-rows: auto auto;
      gap: 0.75rem;
    }
    
    .item-image {
      width: 60px;
      height: 60px;
    }
    
    .item-total {
      grid-column: 3;
      grid-row: 1;
    }
    
    .item-controls {
      grid-column: 1 / -1;
      grid-row: 2;
      flex-direction: row;
      justify-content: space-between;
    }
    
    .cart-actions {
      flex-direction: column;
    }
  }
  
  @media (max-width: 480px) {
    .cart-header {
      padding: 1rem;
    }
    
    .cart-content {
      padding: 0.5rem;
    }
    
    .cart-item {
      padding: 0.75rem;
    }
    
    .cart-summary {
      padding: 1rem;
    }
    
    .cart-actions {
      padding: 0.75rem;
    }
  }
</style>