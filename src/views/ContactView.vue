<template>
  <div>
    <Navbar />
    <EditableTable
      title="Lista de contactos"
      :columns="[
        { label: 'Nombre', field: 'nombre' },
        { label: 'Numero', field: 'numero' },
        { label: 'Descripcion', field: 'descripcion' }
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
