<script>
  import { onMount } from 'svelte';
  import { createEventDispatcher } from 'svelte';
  
  const dispatch = createEventDispatcher();
  
  let products = [];
  let loading = true;
  let error = null;
  let searchTerm = '';
  let selectedCategory = 'all';
  let categories = ['all'];
  
  // Función para obtener los productos
  async function fetchProducts() {
    try {
      loading = true;
      error = null;
      
      const response = await fetch('https://fakestoreapi.com/products');
      
      if (!response.ok) {
        throw new Error(`Error ${response.status}: ${response.statusText}`);
      }
      
      const data = await response.json();
      products = data;
      
      // Extraer categorías únicas
      const uniqueCategories = [...new Set(data.map(product => product.category))];
      categories = ['all', ...uniqueCategories];
      
    } catch (err) {
      error = err.message;
      console.error('Error fetching products:', err);
    } finally {
      loading = false;
    }
  }
  
  // Filtrar productos
  $: filteredProducts = products.filter(product => {
    const matchesSearch = product.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
                         product.description.toLowerCase().includes(searchTerm.toLowerCase());
    const matchesCategory = selectedCategory === 'all' || product.category === selectedCategory;
    
    return matchesSearch && matchesCategory;
  });
  
  function addToCart(product) {
    dispatch('add-to-cart', product);
  }
  
  function viewProduct(product) {
    dispatch('view-product', product);
  }
  
  // Función para formatear precio
  function formatPrice(price) {
    return new Intl.NumberFormat('es-ES', {
      style: 'currency',
      currency: 'USD'
    }).format(price);
  }
  
  // Función para truncar texto
  function truncateText(text, maxLength = 100) {
    if (text.length <= maxLength) return text;
    return text.substring(0, maxLength) + '...';
  }
  
  onMount(() => {
    fetchProducts();
  });
</script>

<div class="productos-container">
  <!-- Header con búsqueda y filtros -->
  <div class="productos-header">
    <h1>Nuestros Productos</h1>
    <p class="subtitle">Descubre nuestra increíble selección de productos</p>
    
    <div class="filters-section">
      <!-- Barra de búsqueda -->
      <div class="search-container">
        <input
          type="text"
          placeholder="Buscar productos..."
          bind:value={searchTerm}
          class="search-input"
        />
        <svg class="search-icon" width="20" height="20" viewBox="0 0 24 24" fill="none">
          <circle cx="11" cy="11" r="8" stroke="currentColor" stroke-width="2"/>
          <path d="m21 21-4.35-4.35" stroke="currentColor" stroke-width="2"/>
        </svg>
      </div>
      
      <!-- Filtro de categorías -->
      <select bind:value={selectedCategory} class="category-select">
        {#each categories as category}
          <option value={category}>
            {category === 'all' ? 'Todas las categorías' : category.charAt(0).toUpperCase() + category.slice(1)}
          </option>
        {/each}
      </select>
    </div>
  </div>
  
  <!-- Contenido principal -->
  <div class="productos-content">
    {#if loading}
      <div class="loading-container">
        <div class="loading-spinner"></div>
        <p>Cargando productos...</p>
      </div>
    {:else if error}
      <div class="error-container">
        <h3>¡Oops! Algo salió mal</h3>
        <p>{error}</p>
        <button class="retry-btn" on:click={fetchProducts}>
          Intentar de nuevo
        </button>
      </div>
    {:else if filteredProducts.length === 0}
      <div class="no-results">
        <h3>No se encontraron productos</h3>
        <p>Intenta con otros términos de búsqueda o cambia la categoría</p>
      </div>
    {:else}
      <!-- Grid de productos -->
      <div class="productos-grid">
        {#each filteredProducts as product (product.id)}
          <div class="product-card">
            <div class="product-image-container">
              <img 
                src={product.image} 
                alt={product.title}
                class="product-image"
                loading="lazy"
              />
              <div class="product-overlay">
                <button 
                  class="overlay-btn view-btn"
                  on:click={() => viewProduct(product)}
                >
                  Ver detalles
                </button>
              </div>
            </div>
            
            <div class="product-info">
              <span class="product-category">{product.category}</span>
              <h3 class="product-title">{product.title}</h3>
              <p class="product-description">
                {truncateText(product.description, 80)}
              </p>
              
              <div class="product-footer">
                <span class="product-price">{formatPrice(product.price)}</span>
                <button 
                  class="add-to-cart-btn"
                  on:click={() => addToCart(product)}
                >
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
                    <path d="M3 3H5L5.4 5M7 13H17L21 5H5.4M7 13L5.4 5M7 13L4.7 15.3C4.3 15.7 4.6 16.5 5.1 16.5H17M17 13V17C17 18.1 16.1 19 15 19H9C7.9 19 7 18.1 7 17V13" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  </svg>
                  Agregar
                </button>
              </div>
            </div>
          </div>
        {/each}
      </div>
    {/if}
  </div>
</div>

<style>
  .productos-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem 1rem;
  }
  
  .productos-header {
    text-align: center;
    margin-bottom: 3rem;
  }
  
  .productos-header h1 {
    font-size: 2.5rem;
    font-weight: 700;
    color: #1f2937;
    margin-bottom: 0.5rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  .subtitle {
    font-size: 1.1rem;
    color: #6b7280;
    margin-bottom: 2rem;
  }
  
  .filters-section {
    display: flex;
    gap: 1rem;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
  }
  
  .search-container {
    position: relative;
    flex: 1;
    max-width: 400px;
  }
  
  .search-input {
    width: 100%;
    padding: 0.75rem 1rem 0.75rem 3rem;
    border: 2px solid #e5e7eb;
    border-radius: 12px;
    font-size: 1rem;
    transition: all 0.3s ease;
    background: white;
  }
  
  .search-input:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  }
  
  .search-icon {
    position: absolute;
    left: 1rem;
    top: 50%;
    transform: translateY(-50%);
    color: #9ca3af;
  }
  
  .category-select {
    padding: 0.75rem 1rem;
    border: 2px solid #e5e7eb;
    border-radius: 12px;
    font-size: 1rem;
    background: white;
    cursor: pointer;
    transition: all 0.3s ease;
    min-width: 200px;
  }
  
  .category-select:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  }
  
  .loading-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 4rem 0;
    color: #6b7280;
  }
  
  .loading-spinner {
    width: 40px;
    height: 40px;
    border: 4px solid #e5e7eb;
    border-top: 4px solid #667eea;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin-bottom: 1rem;
  }
  
  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }
  
  .error-container {
    text-align: center;
    padding: 4rem 2rem;
    color: #ef4444;
  }
  
  .error-container h3 {
    margin-bottom: 1rem;
    color: #dc2626;
  }
  
  .retry-btn {
    margin-top: 1rem;
    padding: 0.75rem 1.5rem;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.3s ease;
  }
  
  .retry-btn:hover {
    background: #5a67d8;
    transform: translateY(-2px);
  }
  
  .no-results {
    text-align: center;
    padding: 4rem 2rem;
    color: #6b7280;
  }
  
  .productos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
    margin-top: 2rem;
  }
  
  .product-card {
    background: white;
    border-radius: 16px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    overflow: hidden;
    transition: all 0.3s ease;
    border: 1px solid #f3f4f6;
  }
  
  .product-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
  }
  
  .product-image-container {
    position: relative;
    height: 240px;
    overflow: hidden;
    background: #f9fafb;
  }
  
  .product-image {
    width: 100%;
    height: 100%;
    object-fit: contain;
    transition: transform 0.3s ease;
    padding: 1rem;
  }
  
  .product-card:hover .product-image {
    transform: scale(1.05);
  }
  
  .product-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.3s ease;
  }
  
  .product-card:hover .product-overlay {
    opacity: 1;
  }
  
  .overlay-btn {
    padding: 0.75rem 1.5rem;
    background: white;
    color: #1f2937;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.3s ease;
  }
  
  .overlay-btn:hover {
    background: #f3f4f6;
    transform: scale(1.05);
  }
  
  .product-info {
    padding: 1.5rem;
  }
  
  .product-category {
    display: inline-block;
    background: #ede9fe;
    color: #7c3aed;
    padding: 0.25rem 0.75rem;
    border-radius: 20px;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    margin-bottom: 0.75rem;
  }
  
  .product-title {
    font-size: 1.125rem;
    font-weight: 600;
    color: #1f2937;
    margin-bottom: 0.5rem;
    line-height: 1.4;
    display: -webkit-box;
   
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  
  .product-description {
    color: #6b7280;
    font-size: 0.9rem;
    line-height: 1.5;
    margin-bottom: 1rem;
  }
  
  .product-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }
  
  .product-price {
    font-size: 1.25rem;
    font-weight: 700;
    color: #059669;
  }
  
  .add-to-cart-btn {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.75rem 1rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.9rem;
    transition: all 0.3s ease;
  }
  
  .add-to-cart-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
  }
  
  /* Responsive Design */
  @media (max-width: 768px) {
    .productos-container {
      padding: 1rem 0.5rem;
    }
    
    .productos-header h1 {
      font-size: 2rem;
    }
    
    .filters-section {
      flex-direction: column;
      align-items: stretch;
    }
    
    .search-container {
      max-width: none;
    }
    
    .category-select {
      min-width: auto;
    }
    
    .productos-grid {
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
    }
    
    .product-card {
      border-radius: 12px;
    }
    
    .product-info {
      padding: 1rem;
    }
    
    .product-footer {
      flex-direction: column;
      align-items: stretch;
      gap: 0.75rem;
    }
    
    .add-to-cart-btn {
      justify-content: center;
    }
  }
  
  @media (max-width: 480px) {
    .productos-grid {
      grid-template-columns: 1fr;
    }
    
    .product-image-container {
      height: 200px;
    }
  }
</style>