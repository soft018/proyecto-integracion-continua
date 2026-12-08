
## GitLab CI/CD

El archivo `.gitlab-ci.yml` define tres etapas: **build** construye las imágenes de la aplicación y PostgreSQL; **test** levanta ambos servicios y ejecuta las pruebas; **deploy** publica la imagen de la aplicación en Docker Hub únicamente desde la rama predeterminada y después de superar las pruebas. Las etiquetas incluyen el SHA corto y el nombre de la rama.

Para publicar desde GitLab, configura en **Settings > CI/CD > Variables**:

- `DOCKERHUB_USERNAME`: usuario de Docker Hub.
- `DOCKERHUB_TOKEN`: token de acceso con permiso de escritura; márcalo como protegido y enmascarado.
- `DOCKERHUB_REPOSITORY`: nombre completo de imagen, por ejemplo `usuario/imagen`.

Protege las variables para que solo estén disponibles en la rama predeterminada protegida. El runner de GitLab debe admitir Docker-in-Docker con TLS. No guardes tokens ni contraseñas en el repositorio.

> Añadir `.gitlab-ci.yml` a GitHub no conecta por sí solo este repositorio con un proyecto de GitLab. Para que un mismo cambio dispare GitLab, configura también la importación/espejo o el webhook correspondiente en GitLab.
