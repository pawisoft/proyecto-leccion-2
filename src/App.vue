<template>
  <div class="container mt-4">
    <!-- FASE 2 -->
    <h1>{{ titulo }}</h1>
    <h5>Encargado: {{ encargado.toUpperCase() }}</h5>
    <img :src="logoUrl" alt="Logo" class="img-fluid mb-3" />

    <!-- FASE 3 -->
    <div class="card p-3 mb-4">
      <div class="mb-3">
        <label class="form-label">Nombre del producto</label>
        <input v-model.trim="nuevoProducto.nombre" type="text" class="form-control" />
      </div>
      <div class="mb-3">
        <label class="form-label">Precio (USD)</label>
        <input v-model.number="nuevoProducto.precio" type="number" class="form-control" />
      </div>
      <div class="mb-3">
        <label class="form-label">Categoría</label>
        <select v-model="nuevoProducto.categoria" class="form-select">
          <option value="Hardware">Hardware</option>
          <option value="Software">Software</option>
          <option value="Accesorios">Accesorios</option>
        </select>
      </div>
      <button 
        @click="registrarProducto" 
        :disabled="!nuevoProducto.nombre" 
        class="btn btn-primary">
        Registrar Producto
      </button>
    </div>

    <!-- FASE 4 -->
    <div v-if="productos.length === 0" class="alert alert-info">
      No hay productos registrados. Ingrese producto.
    </div>

    <div v-else>
      <div class="row">
        <div 
          class="col-md-4 mb-3" 
          v-for="(producto, index) in productos" 
          :key="producto.id">
          <div class="card h-100">
            <div class="card-body">
              <h5 class="card-title">{{ producto.nombre }}</h5>
              <p 
                class="card-text" 
                :class="producto.precio > 100 ? 'text-danger fw-bold' : 'text-success'">
                Precio: ${{ producto.precio }}
              </p>
              <p class="card-text">Categoría: {{ producto.categoria }}</p>
              <button @click="eliminarProducto(index)" class="btn btn-sm btn-danger">
                Eliminar
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- FASE 5 -->
    <div v-show="productos.length > 5" class="alert alert-warning mt-3">
      ⚠️ Capacidad Crítica: demasiados productos registrados. ⚠️
    </div>

    <p v-once>ID de sesión: {{ sessionId }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      titulo: "Gestión de Inventario Tecnológico Sustantiva Tech",
      encargado: "Paulina Pizarro",
      logoUrl: "https://via.placeholder.com/150x80?text=Logo",
      sessionId: "INV-2026-001",
      nuevoProducto: {
        nombre: "",
        precio: 0,
        categoria: "Hardware"
      },
      productos: []
    };
  },
  methods: {
    registrarProducto() {
      const producto = {
        ...this.nuevoProducto,
        id: Date.now()
      };
      this.productos.push(producto);
      this.nuevoProducto = { nombre: "", precio: 0, categoria: "Hardware" };
    },
    eliminarProducto(index) {
      this.productos.splice(index, 1);
    }
  }
};
</script>