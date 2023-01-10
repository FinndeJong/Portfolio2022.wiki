## Camera onderzoek Threejs

### Methode:
[Choose fitting technology](https://ictresearchmethods.nl/Choose_fitting_technology)

### Onderzoek:
#### Available product analysis
Als we praten over de verschillende camera soorten in threejs. Dan hoeven we niet verder te kijken dan de [officiele documentatie](https://threejs.org/docs/). Hierin kan je het kopje camera opzoeken en je vind alle opties.

De opties zijn:

1. CubeCamera
2. StereoCamera
3. PerspectiveCamera
4. OrthographicCamera

Laten we even kort kijken wat deze camera's zijn en wat ze uniek maakt van elkaar.

**CubeCamera**  
CubeCamera is eigenlijk 6 camera's. Zoals in deze [forum](https://discourse.threejs.org/t/what-is-the-difference-between-camera-and-cubecamera/18790) aangegeven word word dit meestal gebruikt om dynamische reflecties te maken zoals [hier](https://sbcode.net/threejs/cubecamera/). Dit is eigenlijk de enige echte gebruikscase.  
Dit komt omdat CubeCamera eigenlijk 6 andere camera's is die later op deze lijst komen.

**StereoCamera**  
StereoCamera is eigenlijk twee camera's. Net zoals hiervoor zijn dit vaak camera's die later op de lijst komen. Ook de StereoCamera heeft een bepaalde 'niche usecase'. Eén van deze usecases is Anaglyph 3D. De andere usecase is Parallax barrier. Dit is eigenlijk hoe je ogen werken. Alleen ons brein maakt er 1 plaatje van.  
Voor meer informatie zie:  
[Anaglyph 3D](https://en.wikipedia.org/wiki/Anaglyph_3D) 
[Parallax barrier](https://en.wikipedia.org/wiki/Parallax_barrier)

**PerspectiveCamera**  
Nu komen we bij de interessante camera's. De PersepectiveCamera is een camera die het dicht bij hoe wij de wereld zien is. Zoals de naam al aangeeft, het gebruikt perspectief. Dus models dichtbij zijn groter dan models ver weg. Al is de model ver weg objectief groter. Dit is de meest gebruikte camera in onderandere games maar ook vrijwel alles 3D. Voor meer informatie klik [hier](https://www.sciencedirect.com/topics/engineering/perspective-camera).

**OrthographicCamera**  
OrthographicCamera lijkt op de PerspectiveCamera maar er is een groot verschil. zoals de PerspectiveCamera is dit niet een collectie van camera's. Dit is een camera die een [Orthografisch perspectief](https://en.wikipedia.org/wiki/Orthographic_projection) geeft. Dit is een perspectief dat 3D objecten in 2D laat zien. Een voorbeeld is de figuurtjes in Lego sets. De overview hoe je Lego eruit moet zien. Ook word dit in games gebruikt om de UI neer te zetten zoals HP, Mana etc.

#### Criteria
Hier ga ik de criteria voor de camera die ik ga gebruiken zijn.
Om een goed beeld te krijgen waar ik naar zoek. Moet je nu naar je monitoren/laptop kijken. Zo wil ik de camera hebben. Oftewel, deze criteria spelen er.

- De camera moet in perspectief staan
- De camera moet geen onnatuurlijke effecten toevoegen


#### Prototypes
Ik heb geen aparte prototypes gemaakt van de camera's aangezien me dit onnodig veel werk koste. Maar om zeker te zijn van de keuze die ik in mijn hoofd heb (zie volgende onderdeel voor de keuze), heb ik hier een lijst aan voorbeelden die ik heb gebruikt om een goed idee te hebben wat alles kan.

CubeCamera:
- https://threejs.org/examples/#webgl_materials_cubemap_dynamic 
- https://sbcode.net/threejs/cubecamera/ 
- https://pierfrancesco-soffritti.medium.com/dynamic-reflections-in-three-js-2d46f3378fc4 

StereoCamera:
- https://threejs.org/examples/#webgl_effects_anaglyph 
- https://threejs.org/examples/#webgl_effects_stereo 
- https://www.youtube.com/watch?v=GpU1Vx-b3VA 
- https://www.youtube.com/watch?v=8-JlDDv2esI 

PerspectiveCamera:
- https://threejs.org/examples/?q=camera#webgl_camera
- https://threejs.org/examples/?q=camera#webgl_camera_cinematic
- https://dustinpfister.github.io/2018/04/07/threejs-camera-perspective/ 
- https://r105.threejsfundamentals.org/threejs/lessons/threejs-cameras.html 

OrthographicCamera:
- https://threejs.org/examples/?q=camera#webgl_camera
- https://threejs.org/examples/#webgl_shadowmap 


#### Most suitable
Na de criteria kan je al meteen zien dat OrthographicCamera het niet word, ook is de StereoCamera overbodig uitgebreid. En aangezien reflecterende materials geen onderdeel is van mijn criteria, blijft eigenlijk alleen PerspectiveCamera over. 

### Bronnen:
- https://threejs.org
- https://discourse.threejs.org/t/what-is-the-difference-between-camera-and-cubecamera/18790/3  
& alle bronnen die hiervoor gelinked zijn