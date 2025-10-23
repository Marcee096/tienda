<script>
  import Menu from './lib/Menu.svelte';
  import Productos from './lib/Productos.svelte';
  import Carrito from './lib/Carrito.svelte';
  
  let carrito;
  let menu;
  let cartItemCount = 0;
  
  function handleAddToCart(event) {
    console.log('Agregando producto al carrito:', event.detail);
    carrito.addProduct(event.detail);
  }
  
  function handleCartToggle() {
    carrito.toggleCart();
  }

  function handleCheckout(data) {
    console.log('Procediendo al checkout:', data);
    // Aquí puedes agregar la lógica para el proceso de pago
    alert(`Total a pagar: ${data.total.toFixed(2)} USD`);
  }
  
  function handleCartUpdated(data) {
    cartItemCount = data.count;
    console.log('Carrito actualizado. Total items:', cartItemCount);
  }
  
  // Manejar eventos del menú
  function handleMenuCartClick() {
    carrito.toggleCart();
  }
  
  function handleMenuLoginClick() {
    alert('Funcionalidad de login - Por implementar');
  }
  
  function handleMenuRegisterClick() {
    alert('Funcionalidad de registro - Por implementar');
  }
  
  function handleMenuUserProfileClick() {
    alert('Perfil de usuario - Por implementar');
  }
  
  function handleViewProduct(event) {
    console.log('Ver detalles del producto:', event.detail);
    alert(`Ver detalles de: ${event.detail.title}`);
  }
</script>

<main>
  <Menu 
    bind:this={menu}
    {cartItemCount}
    on:cart-clicked={handleMenuCartClick}
    on:login-clicked={handleMenuLoginClick}
    on:register-clicked={handleMenuRegisterClick}
    on:user-profile-clicked={handleMenuUserProfileClick}
  />
  <Productos 
    on:add-to-cart={handleAddToCart}
    on:view-product={handleViewProduct}
  />
  <Carrito 
    bind:this={carrito} 
    onCheckout={handleCheckout}
    onCartUpdated={handleCartUpdated}
  />
</main>

<style>
  main {
    width: 100%;
    min-height: 100vh;
    background-color: #f8fafc;
  }
  
  :global(body) {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
      'Ubuntu', 'Cantarell', 'Open Sans', 'Helvetica Neue', sans-serif;
    background-color: #f8fafc;
  }
  
  :global(*) {
    box-sizing: border-box;
  }
</style>
