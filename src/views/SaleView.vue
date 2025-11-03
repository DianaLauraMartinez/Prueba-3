<template>
  <div>
    <Navbar />
    <EditableTable
      title="Inventario"
      :columns="[
        { label: 'Producto', field: 'producto' },
        { label: 'Descripcion', field: 'descripcion' },
        { label: 'Stock', field: 'stock' },
        { label: 'numero de serie', field: 'numero' }
      ]"
    />
  </div>
</template>

<script>
import Navbar from '@/components/Navbar.vue'
import EditableTable from '@/components/EditableTable.vue'

export default {
  components: { Navbar, EditableTable }
}
</script>
