## 3D objecten in ThreeJS

### Methode:
[Available product analysis](https://ictresearchmethods.nl/Available_product_analysis)

### Onderzoek:
Uit de verschillende bronnen die ik heb gebruikt ben ik op enkele methodes gekomen om 3D objecten in ThreeJS te maken / krijgen.

Dit zijn:
1. Gebruik van Meshes en shapes.  
   Dit is een manier die je in de standaard app ziet, dit is erg nuttig voor veel voorkomende vormen zoals kubus, bal en cylinders.
2. Het gebruik van GLTFLoader  
   Dit is een loader om GLTF en GLB files te laden.
3. Het gebruik van FBXLoader  
   Dit is een loader om FBX files te laden. FBX is complex en houd veel data zoals models, UV data, joints, animaties en nog veel meer. Voor meer informatie zie [hier](https://en.wikipedia.org/wiki/FBX).
4. Het gebruik van OBJLoader  
   Dit is een loader om OBJ files te laden. OBJ files zijn origneel bedacht door [Wavefront Technologies](https://en.wikipedia.org/wiki/Wavefront_Technologies). OBJ is simpel met alleen data van 3D geometrie. waaronder de vertexen, UV posities en texture coördinaten.


### Bronnen:
- https://r105.threejsfundamentals.org/threejs/lessons/threejs-primitives.html
- https://codehs.com/tutorial/mattarnold/create-3d-objects-with-threejs 
- https://threejs.org/docs/#manual/en/introduction/Loading-3D-models 
- https://discoverthreejs.com/book/first-steps/load-models/ 
- https://en.wikipedia.org/wiki/Wavefront_.obj_file
- https://en.wikipedia.org/wiki/FBX 
- https://en.wikipedia.org/wiki/GlTF 


## Welke 3D object methode moet ik gebruiken?

### Methode:
[Multi-criteria decision making](https://ictresearchmethods.nl/Multi-criteria_decision_making)

### Onderzoek:
Laat ik eerst criteria stellen waarn mijn oplossing moet doen.

#### Criteria:
1. De methode moet compatible zijn met ThreeJS.
2. De methode moet complexe 3D objecten kunnen maken/laden.
   (Denk aan vormen zoals je keyboard, complexer dan een kubus bijvoorbeeld)
3. De methode moet zo nieuw mogelijk zijn.
   (Uit welk jaar komt de file format die de loaders proberen te laden)
4. De methode moet exporteerbaar zijn in Blender.

Ik denk dat we nu wel een aantal criteria hebben.
Laten we een tabel opzetten.

|                 | Compatible | Complexe vormen | Nieuw   | Exporteerbaar Blender |
|-----------------|------------|-----------------|---------|:---------------------:|
| Meshes & Shapes | [Voldoet](https://threejs.org/docs/index.html?q=geometry#manual/en/introduction/Creating-a-scene)    | Voldoet niet    | X       | X                     |
| GLTFLoader      | [Voldoet](https://threejs.org/docs/index.html?q=gltf#examples/en/loaders/GLTFLoader)    | Voldoet         | [2017](https://en.wikipedia.org/wiki/GlTF)*   | [Voldoet](https://all3dp.com/2/blender-file-format-overview/)**             |
| FBXLoader       | [Voldoet](https://threejs.org/docs/#manual/en/introduction/Loading-3D-models)    | Voldoet         | [1996](https://en.wikipedia.org/wiki/FBX)*** | [Voldoet](https://all3dp.com/2/blender-file-format-overview/)              |
| OBJLoader       | [Voldoet](https://threejs.org/docs/index.html?q=loader#examples/en/loaders/OBJLoader)    | Voldoet         | [1980](https://en.wikipedia.org/wiki/Wavefront_.obj_file)    | [Voldoet](https://all3dp.com/2/blender-file-format-overview/)               |

*GLTF 1 is uitgekomen in 2015 en GLTF 2 die tegenwoordig gebruikt word kwam uit in 2017. Daarnaast is in July 2022 GLTF 2.0 toegevoegd aan de ISO/IEC internationale standaard.  
**GLTFLoader kan zowel GLTF als GLB gebruiken hierbij is GLB de binary veriant van GLTF, ze zijn beide exporteerbaar vanuit Blender.  
***FBX als file is uitgekomen in 1996. Echter hiervoor bestond het al als FLM, waarvan ik de release date niet van kan vinden.

Kijkend naar de resultaten van de criteria, lijkt Meshes & shapes meteen af te vallen. Daarna blijven GLTFLoader, FBXLoader en OBJLoader over. Deze laden elk hun eigen file format. Hierdoor heb ik een criteria opgesteld die kijkt naar uit welk jaar de file format komen. Je ziet meteen dat GLTF 1 en 2 in dat opzicht veel nieuwer zijn dan FBX en OBJ.

***Daarom ga ik GLTFLoader gebruiken.***

### Bronnen:
1. https://en.wikipedia.org/wiki/GlTF 
2. https://docs.blender.org/manual/en/latest/files/import_export.html#:~:text=Luckily%2C%20Blender%20offers%20a%20wide,the%20use%20of%20Add%2Dons.