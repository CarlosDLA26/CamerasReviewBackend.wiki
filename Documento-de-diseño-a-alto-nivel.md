# 1. Camera Reviews System
---
## Problema a resolver
La empresa "RandomCameraReviews" necesita un sistema que permita que fotografos profesionales suban "reviews" de Camaras fotograficas, para que cualquier persona desde cualquier parte del mundo pueda buscar los los reviews y comprarlas a través de su portal.
La empresa cuenta con un equipo de developers especializado en FrontEnd que realizará un portal para que los editores suban los "reviews" y los usuarios puedan verlos, y han solicitado que tu como especista en Backend, les proporciones un sistema, incluyendo API que permita  realizar lo siguiente:

* Subir reviews de Camaras fotograficas.
* Obtener el contenido de los reviews para mostrarlo en vistas del portal en sus versiones web y mobile.
* Manejo de usuarios para editores (no incluye visitantes que leen los reviews)

Tambien se sabe que la empresa "RandomCameraReviews" planea distribuir mayormente en America del Sur donde esta su mercado mas grande, pero tambien tienen ventas en norte america, Europa, y muy pocas en Asia.

## 1.1. Alcance (Scope)
### 1.1.1. Casos de uso
* Un usuario con perfil de editor debe poder subir reviews de una cámara
* Un usuario con perfil de editor debe poder subir reviews de un lente de una cámara
* Como un usuario no registrado poder leer un review de una cámara
* Como un usuario no registrado poder leer un review de un lente de una cámara
* Como un usuario no registrado poder buscar un review de una cámara
* Como un usuario no registrado poder buscar un review de un lente de una cámara

### 1.1.2. Out of Scope (casos de uso no soportados)
* Como un usuario no registrado poder subir un review de una cámara
* Como un usuario no registrado poder subir un review de un lente de una cámara
* Como un usuario no registrado poder comentar una cámara de uno de los reviews
* Como un usuario no registrado poder comentar un lente de una cámara de uno de los reviews
* Como usuario no registrado me gustaria registrarme
* Como usuario no registrado me gustaria poder compartir una review en mis redes sociales
* Como un usuario no registrado poder filtrar la búsqueda de una review
---
## 1.2. Arquitectura

### 1.2.1. Diagramas
#### 1.2.1.1. Diagrama de alto nivel del sistema
![](http://drive.google.com/uc?export=view&id=1_oov58Be2AuUISnyf3ferc-KBPEY4Pks)
#### Tecnologías usadas
![](http://drive.google.com/uc?export=view&id=18cPkPfXxHHUYIxk3t2mdQsm49EH-syEt)

### 1.2.2. Modelo de datos
#### 1.2.2.1. Modelo de entidades de base de datos
![](http://drive.google.com/uc?export=view&id=1Ke-SxaTX5ZQCVlbOM0jYT2H_di_9YPfF)
#### Modelo entidad relación de base de datos
![](http://drive.google.com/uc?export=view&id=15D7nYEhKpZFAB6Y7R4QfFgp7yG8jzZNf)
#### 1.2.2.2. Modelos Json
##### 1.2.2.2.1. get_review
###### Entrada
```javascript
{id_review: "1"}
```
###### Salida
```javascript
{
    review: {
	id_review: "1",
	title: "Título ejemplo",
	images: [imgs],
	editor_name: "Editor 1",
	editor_id: "1",
	content: "Contenido de la reseña"
    }
}
```
##### 1.2.2.2.2. search_review
###### Entrada
```javascript
{review_to_search: "review a buscar"}
```
###### Salida
```javascript
{
    reviews: [
	{
	    id: "1",
	    title: "Título review",
	    editor_name: "Editor 1",
	    editor_id: "1"
	}
    ]
}
```
##### 1.2.2.2.3. upload_review
###### Entrada
```javascript
{
    title: "Título reseña",
    images: [imgs],
    content: "Contenido reseña",
    editor_id: "1"
}
```
###### Salida
```javascript
{
    review: {
	id_review: "1",
	title: "Título ejemplo",
    }
}
```
