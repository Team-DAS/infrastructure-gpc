# 🚀 Infrastructure GPC

<div align="center">

![Terraform](https://img.shields.io/badge/Terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![IaC](https://img.shields.io/badge/IaC-Infrastructure%20as%20Code-blue?style=for-the-badge)

**Infraestructura como Código para despliegues en Kubernetes**

</div>

---

## 📋 Descripción

Este repositorio contiene el **código Terraform** para desplegar y gestionar la infraestructura en **Kubernetes**. 

Utilizamos Infrastructure as Code (IaC) para garantizar:
- ✅ Despliegues reproducibles y consistentes
- ✅ Control de versiones de la infraestructura
- ✅ Automatización de la gestión de recursos
- ✅ Documentación implícita del estado de la infraestructura

## 🏗️ ¿Qué es Terraform?

[Terraform](https://www.terraform.io/) es una herramienta de código abierto de HashiCorp que permite definir y aprovisionar infraestructura mediante código declarativo. Con Terraform puedes:

- Crear, modificar y eliminar recursos de infraestructura
- Gestionar el ciclo de vida completo de la infraestructura
- Trabajar con múltiples proveedores de cloud y servicios

## ☸️ ¿Qué es Kubernetes?

[Kubernetes](https://kubernetes.io/) es una plataforma de orquestación de contenedores de código abierto que automatiza el despliegue, escalado y gestión de aplicaciones en contenedores.

## 🚦 Prerrequisitos

Antes de trabajar con este repositorio, asegúrate de tener instalado:

- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- [kubectl](https://kubernetes.io/docs/tasks/tools/) - Cliente de línea de comandos de Kubernetes
- Acceso configurado a tu cluster de Kubernetes
- Credenciales apropiadas para el cluster

## 📦 Estructura del Proyecto

```
infrastructure-gpc/
├── README.md           # Este archivo
├── main.tf            # Configuración principal de Terraform
├── variables.tf       # Variables de entrada
├── outputs.tf         # Valores de salida
├── providers.tf       # Configuración de providers
└── modules/           # Módulos reutilizables
```

## 🛠️ Uso

### Inicializar Terraform

```bash
terraform init
```

### Planificar cambios

```bash
terraform plan
```

### Aplicar cambios

```bash
terraform apply
```

### Destruir recursos

```bash
terraform destroy
```

## ⚙️ Configuración

Las variables de configuración se pueden personalizar mediante:

1. Archivo `terraform.tfvars`
2. Variables de entorno (`TF_VAR_*`)
3. Parámetros de línea de comandos (`-var`)

## 🔒 Seguridad

- **No commits de secretos**: Nunca incluyas credenciales o información sensible en el código
- **Variables sensibles**: Usa `sensitive = true` en las variables que contengan información confidencial
- **State remoto**: Considera usar un backend remoto con cifrado para el archivo de estado

## 🤝 Contribución

1. Crea una rama desde `main`
2. Realiza tus cambios
3. Ejecuta `terraform fmt` para formatear el código
4. Ejecuta `terraform validate` para validar la configuración
5. Crea un Pull Request

## 📝 Notas

- Este proyecto sigue las mejores prácticas de Terraform
- La infraestructura se gestiona de forma declarativa
- Todos los cambios deben pasar por revisión de código

## 📚 Recursos Adicionales

- [Documentación de Terraform](https://www.terraform.io/docs)
- [Documentación de Kubernetes](https://kubernetes.io/docs/home/)
- [Terraform Kubernetes Provider](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs)

---

<div align="center">

**Hecho con ❤️ por el equipo GPC**

</div>