<template>
  <div>
    <Navbar />
    <EditableTable
      title="Lista de Productos"
      :columns="[
        { label: 'Producto', field: 'producto' },
        { label: 'Precio', field: 'precio' },
        { label: 'Stock', field: 'stock' }
      ]"
    />
  </div>
</template>

<script>
import Navbar from '@/components/Navbar.vue'
import EditableTable from '@/components/EditableTable.vue'

export default {
  name: 'VistaOne',
  components: { Navbar, EditableTable }
}
</script>
