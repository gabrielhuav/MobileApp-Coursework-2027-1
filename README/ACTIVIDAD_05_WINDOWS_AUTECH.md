# Prompt para Windows · Actividad 5 · Tutorial de AUTECH

Trabaja en la copia local de [MobileApp-Coursework-2027-1](https://github.com/gabrielhuav/MobileApp-Coursework-2027-1) en la rama `main`. Haz `git pull` primero. En la Mac ya se armó el tutorial `17DICIEMBRE2026/08_Tutorial_Publicar_AUTECH_en_App_Store_DAMN.pptx` (18 diapositivas, con autor) a partir del diseño del tutorial 07. La Mac no tiene PowerPoint, así que el PDF se exporta aquí.

**Contexto:** AUTECH 1.1.2, compilación 8, se envió a App Review el 17 de diciembre de 2026 y quedó «Pendiente de revisión». El tutorial documenta hasta el envío. No inventes la aprobación ni la publicación.

## 1. Revisar y exportar

1. Comprueba que el PPTX sea el archivo real y no un puntero de LFS: `git lfs pull` y que pese unos 5,9 MB.
2. Ábrelo en PowerPoint. Si pide reparar el archivo, no lo guardes y reporta el aviso.
3. Revisa las 18 diapositivas: texto dentro de sus cuadros, acercamientos legibles, recuadros sobre el dato correcto, folio abajo a la derecha. En la diapositiva 13 el correo del docente debe verse difuminado. Corrige solo desbordes de texto, sin cambiar el contenido.
4. Exporta `17DICIEMBRE2026/08_Tutorial_Publicar_AUTECH_en_App_Store_DAMN.pdf` (Archivo → Exportar → Crear PDF/XPS) y comprueba que tenga 18 páginas en el mismo orden.

## 2. Release

1. Crea un borrador de release con el tag `app-store-actividad-05-autech-2027-1` y el título **DAMN 2027-1 · Actividad 5 · AUTECH en App Store**.
2. Sube el PPTX y el PDF, verifica que se descarguen y publica.
3. No modifiques los releases `material-2027-1` ni `app-store-actividad-05-2027-1`.

## 3. Repositorio

1. Agrega el PDF con LFS (`17DICIEMBRE2026/.gitattributes` ya lo marca) y verifica con `git lfs ls-files`.
2. En `material/README.es.md`, bajo la Actividad 5, después de «Descargar el tutorial en PDF», agrega:
   ```markdown
     - [Ver el release del caso AUTECH](https://github.com/gabrielhuav/MobileApp-Coursework-2027-1/releases/tag/app-store-actividad-05-autech-2027-1)
     - [Descargar el tutorial de AUTECH en PDF](https://github.com/gabrielhuav/MobileApp-Coursework-2027-1/releases/download/app-store-actividad-05-autech-2027-1/08_Tutorial_Publicar_AUTECH_en_App_Store_DAMN.pdf)
   ```
3. En `material/README.md`, después de «Download the PDF walkthrough (Spanish)», agrega:
   ```markdown
     - [View the AUTECH walkthrough release (Spanish)](https://github.com/gabrielhuav/MobileApp-Coursework-2027-1/releases/tag/app-store-actividad-05-autech-2027-1)
     - [Download the AUTECH PDF walkthrough (Spanish)](https://github.com/gabrielhuav/MobileApp-Coursework-2027-1/releases/download/app-store-actividad-05-autech-2027-1/08_Tutorial_Publicar_AUTECH_en_App_Store_DAMN.pdf)
   ```
4. Commit en español y push a `main`. Comprueba que los cuatro enlaces abran.

## 4. AUTECH en el repositorio original

En la copia de AUTECH, la rama `ios/preparacion-app-store` ya está en el fork `gabrielhuav/Autech-TT2`. Súbela también al original `Victor-Estrada-git/Autech-TT2` con el mismo nombre:

```bash
git fetch https://github.com/gabrielhuav/Autech-TT2.git ios/preparacion-app-store
git push https://github.com/Victor-Estrada-git/Autech-TT2.git FETCH_HEAD:refs/heads/ios/preparacion-app-store
```

No abras ni unas PR: la rama se une a `main` hasta que Apple apruebe la app.

**Límite:** no publiques en Classroom, no cambies App Store Connect y no toques la Práctica 10. Entrega las rutas, los enlaces de descarga y lo que haya quedado sin verificar.
