# Script-de-Terraform-15-P2

Este proyecto de Terraform automatiza el despliegue en Azure de una máquina virtual Ubuntu (`Standard_B1s` en `eastus`) con su red virtual, subred, IP pública, interfaz de red y un grupo de seguridad que abre únicamente el puerto 80 para tráfico web, bloqueando la versión del proveedor (`~> 3.0`) para evitar rupturas por actualizaciones externas e instalando Apache automáticamente al iniciar mediante un script en Base64 (`custom_data`), además de devolver la IP pública como salida al finalizar.
