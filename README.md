[guia-libro-historia.html](https://github.com/user-attachments/files/35561557/guia-libro-historia.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Guía de estudio: El libro de la historia</title>
<style>
:root{--bg:#faf7f2;--card:#fff;--ink:#241f1a;--mut:#6b6258;--acc:#8a3b1e;--acc2:#f1e4d8;--line:#e5dccf}
@media (prefers-color-scheme:dark){:root{--bg:#171512;--card:#211e1a;--ink:#efe8de;--mut:#a89d8f;--acc:#e0875f;--acc2:#33271f;--line:#3a342d}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 Georgia,'Times New Roman',serif}
header{padding:28px 18px 18px;max-width:820px;margin:auto}
header small{color:var(--acc);letter-spacing:.12em;text-transform:uppercase;font:600 12px system-ui}
h1{font-size:28px;line-height:1.2;margin:6px 0 8px}
header p{color:var(--mut);margin:0}
nav{position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--line);z-index:5}
nav div{max-width:820px;margin:auto;display:flex;gap:6px;overflow-x:auto;padding:10px 18px;scrollbar-width:none}
nav button{flex:none;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:999px;padding:7px 14px;font:500 14px system-ui;cursor:pointer}
nav button.on{background:var(--acc);border-color:var(--acc);color:#fff}
main{max-width:820px;margin:auto;padding:18px}
.sec{display:none}.sec.on{display:block}
.era{font:600 13px system-ui;color:var(--acc);letter-spacing:.08em;text-transform:uppercase}
h2{font-size:24px;margin:2px 0 10px}
h3{font:700 13px system-ui;letter-spacing:.1em;text-transform:uppercase;color:var(--mut);margin:26px 0 10px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 16px;margin:0 0 10px}
.lead{font-size:17px}
.tl{list-style:none;margin:0;padding:0 0 0 14px;border-left:2px solid var(--line)}
.tl li{position:relative;padding:0 0 12px 14px}
.tl li:before{content:"";position:absolute;left:-22px;top:9px;width:10px;height:10px;border-radius:50%;background:var(--acc)}
.tl b{display:block;font:700 14px system-ui;color:var(--acc)}
.tl span{font-size:15px}
ul.k{margin:0;padding-left:20px}ul.k li{margin:6px 0}
details{background:var(--card);border:1px solid var(--line);border-radius:14px;margin:0 0 10px;padding:0}
summary{cursor:pointer;padding:13px 16px;font-weight:600;list-style:none}
summary::-webkit-details-marker{display:none}
summary:before{content:"＋";color:var(--acc);margin-right:8px;font-family:system-ui}
details[open] summary:before{content:"－"}
details div{padding:0 16px 14px;color:var(--mut);font-size:15px}
.q{background:var(--acc2);border-radius:14px;padding:13px 16px;margin:0 0 10px}
.q:before{content:"💬 ";}
.tag{display:inline-block;font:600 12px system-ui;background:var(--acc2);color:var(--acc);border-radius:6px;padding:2px 8px;margin:0 4px 4px 0}
.quiz .card button{font:500 14px system-ui;border:1px solid var(--acc);background:none;color:var(--acc);border-radius:8px;padding:5px 12px;cursor:pointer;margin-top:8px}
.ans{display:none;margin-top:8px;font-size:15px;color:var(--mut)}
.ans.on{display:block}
footer{max-width:820px;margin:auto;padding:10px 18px 40px;color:var(--mut);font:13px system-ui}
</style>
</head>
<body>
<header>
<small>Biblioteca de Alvaro · Guía de estudio</small>
<h1>El libro de la historia</h1>
<p>DK · 345 páginas · unos 80 acontecimientos clave, de los orígenes humanos a la actualidad, en seis grandes etapas.</p>
</header>
<nav><div id="tabs"></div></nav>
<main id="app"></main>
<footer>Guía elaborada a partir del índice, la introducción y los cuadros «En contexto» de cada capítulo del libro. Las fechas se dan como aparecen en el libro o como aproximación (c. = hacia).</footer>
<script>
const S=[
{id:"intro",tab:"Cómo leerlo",era:"Introducción",title:"Para qué sirve la historia",
lead:"El libro parte de una idea: el objetivo último de la historia es que el ser humano se conozca a sí mismo. Sin ella no podríamos comprender nuestras vidas.",
tl:[["Siglo V a. C.","Heródoto (que acuña la palabra «historia», «investigación» en griego) y Tucídides intentan responder sobre el pasado con pruebas y testigos."],["Edad Media","El cristianismo ve los hechos como obra de la providencia; el árabe Ibn Jaldún pide verificar los relatos. En 1085, bajo los Song, se publica una enorme crónica china de casi 1400 años."],["Renacimiento","Los humanistas redescubren la Antigüedad y consolidan la historia como disciplina; nace la historiografía moderna en Europa occidental."]],
key:["Cada capítulo une un hecho concreto con sus causas («Antes») y consecuencias («Después»).","Las conexiones entre capítulos importan más que memorizar fechas sueltas.","Seis etapas: Orígenes, Civilizaciones antiguas, Mundo medieval, Edad Moderna, Sociedades cambiantes y Mundo contemporáneo."],
deb:["¿La historia es una ciencia, un relato o una forma de memoria? ¿Qué cambia si se escribe desde los vencedores?","Santayana dice que quien olvida el pasado está condenado a repetirlo. ¿Es cierto o es una frase cómoda?"],
det:[]},
{id:"s1",tab:"1 · Orígenes",era:"Hace 200 000 años – 3500 a. C.",title:"Los orígenes",
lead:"Del Homo sapiens africano a las primeras aldeas agrícolas: el ser humano se expande por el planeta, crea arte y aprende a producir su comida.",
tl:[["Hace 200 000 años","El Homo sapiens evoluciona en África."],["Hace 60 000–45 000 años","Los primeros humanos llegan a Australia, un viaje marítimo de enorme mérito."],["Hace 45 000–40 000 años","Llegada a Europa; extinción de los neandertales."],["Altamira (descubierta en 1880)","Las pinturas rupestres, tan impresionantes que muchos académicos las tomaron por falsas."],["c. 9700 a. C.","Fin del Pleistoceno: inicio del clima cálido y estable actual."],["c. 9000–8000 a. C.","Se consolida la agricultura en Oriente Próximo; Çatalhöyük (Anatolia) se desarrolla hace unos 10 000 años."],["c. 3500 a. C.","Primeras ciudades en Mesopotamia."]],
key:["Migración: grupos pequeños se dispersan y se adaptan a hábitats muy distintos.","Arte y cultura paleolítica muestran pensamiento simbólico.","El clima condiciona la vida: glaciaciones, niveles del mar, extinciones.","Revolución neolítica: cultivar y almacenar permite crecer en población y desigualdad."],
deb:["¿La agricultura fue un progreso para la humanidad o un cambio con costos (trabajo, enfermedades, desigualdad)?","El clima cambió antes sin humanos. ¿En qué se parece y en qué no al cambio climático actual?"],
det:[["Pinturas de Altamira","Cueva cerca de Santander, casi 300 m de pasajes y cámaras, con algunos de los mejores ejemplos de arte paleolítico."],["Çatalhöyük","Gran asentamiento neolítico en Anatolia, ejemplo de vida sedentaria temprana."]]},
{id:"s2",tab:"2 · Antiguas",era:"6000 – 500 a. C. y después",title:"Civilizaciones antiguas",
lead:"Surgen ciudades, escritura, leyes, religiones universales y los primeros grandes imperios, hasta la caída de Roma en Occidente.",
tl:[["c. 1780 a. C.","Código de Hammurabi: leyes escritas para llevar la justicia a la tierra."],["c. 1264 a. C.","Ramsés II manda construir los templos de Abu Simbel."],["c. 500 a. C.","Siddhartha Gautama predica el budismo: el apego es la raíz del sufrimiento."],["490–449 a. C.","Guerras médicas entre Persia y las ciudades griegas (Leónidas y los 300 espartanos)."],["Siglo V a. C.","Democracia ateniense bajo Pericles; nacen la filosofía y la ciencia griegas."],["Siglo IV a. C.","Conquistas de Alejandro Magno; mundo helenístico."],["221 a. C.","Shi Huangdi, primer emperador, unifica China."],["44 a. C.","Asesinato de Julio César; fin de la República romana."],["312","Batalla del puente Milvio: Constantino y el cristianismo («con este signo vencerás»)."],["410","Saqueo de Roma por los visigodos."],["476","Cae el último emperador romano de Occidente."]],
key:["Más agricultura y población exigen leyes, registros y administración.","Grecia inventa la política como debate público (con límites: no todos eran ciudadanos).","Un solo hombre pudo unificar China para siglos: Shi Huangdi.","El cristianismo pasa de religión perseguida a oficial (380) y condiciona a Europa.","Las invasiones nómadas debilitan a Roma Occidental."],
deb:["Hammurabi fijó penas por escrito. ¿Escribir la ley limita el arbitrio del poderoso o solo lo legitima?","¿Fue la Atenas de Pericles una democracia «de verdad» si excluía a mujeres, esclavos y extranjeros?","César: ¿tirano o reformador? ¿Justifica el fin de la República su asesinato?"],
det:[["Democracia ateniense","Constitución con separación de poderes; Pericles fue el político clave durante unos 30 años."],["Alejandro Magno","Imperio rapidísimo que difundió la cultura griega; tras su muerte sus generales formaron tres reinos helenísticos."],["Caída de Roma","Presión de pueblos nómadas, pérdida de poder económico y militar, fronteras debilitadas."]]},
{id:"s3",tab:"3 · Medieval",era:"500 – 1492",title:"El mundo medieval",
lead:"Un mundo policéntrico: Bizancio, el islam, la Europa cristiana, China, los mongoles, África occidental, el sudeste asiático y América prehispánica.",
tl:[["536","Belisario reconquista Roma para Bizancio."],["c. 610","Mahoma recibe la revelación; nace el islam."],["800","Coronación de Carlomagno como emperador."],["755–763","Rebelión de An Lushan debilita a la China Tang."],["762","Fundación de Bagdad: edad de oro de la ciencia islámica."],["793","Los vikingos saquean Lindisfarne."],["1078","Querella de las investiduras: Iglesia contra poder imperial."],["1099","Los cruzados toman Jerusalén."],["1192","Minamoto Yoritomo se proclama sogún en Japón."],["1215","Carta Magna: el rey también debe cumplir la ley."],["1279","Qubilay Kan conquista a los Song del Sur."],["1324","Mansa Musa peregrina a La Meca con su riqueza en oro."],["1347","La peste negra llega a Europa."],["1368","Hongwu funda la dinastía Ming."],["1492","Cae Granada: fin de la Reconquista."]],
key:["El islam une comercio, ciencia y religión desde Córdoba hasta Bagdad.","Los mongoles crean una vía de comercio e ideas (Marco Polo, Ruta de la Seda).","Europa medieval: poder compartido entre reyes, nobles e Iglesia.","La peste negra transforma población, economía y mentalidades.","Aztecas e incas, jemeres, Malí, Corea de Sejong: la historia no es solo europea."],
deb:["La Carta Magna limitó al rey. ¿Es el origen real del Estado de derecho o un pacto entre élites?","¿Fueron las cruzadas una guerra religiosa, económica o política?","La «Edad Oscura» ¿es una etiqueta justa si Bagdad y Angkor florecían?"],
det:[["Bagdad","Centro de traducción y ciencia; sus obras llegan a Europa a través de al-Ándalus."],["Los mongoles","Gengis Kan funda el imperio en 1206; Qubilay gobierna China como dinastía Yuan."],["Peste negra","Mata a gran parte de la población y desata persecuciones, como las de judíos en 1349."]]},
{id:"s4",tab:"4 · Moderna",era:"1420 – 1795",title:"La Edad Moderna",
lead:"Océanos conectados, imperios coloniales, Reforma, absolutismo y nuevas ideas científicas: nace el mundo globalizado.",
tl:[["1453","Cae Constantinopla ante los otomanos."],["1492","Colón llega a América."],["1494","Tratado de Tordesillas reparte el Nuevo Mundo entre España y Portugal."],["1517","Lutero y las 95 tesis: comienza la Reforma."],["1618","Defenestración de Praga: estalla la guerra de los Treinta Años."],["1620","El Mayflower llega a Norteamérica."],["1649","Ejecución de Carlos I de Inglaterra."],["1672","Real Compañía Inglesa de África: auge del comercio de esclavos."],["1687","Newton publica los Principia."],["1703","Pedro el Grande funda San Petersburgo."],["1751","Diderot publica la Enciclopedia."],["1759","Batalla de Quebec (guerra de los Siete Años)."]],
key:["Intercambio colombino: plantas, animales, enfermedades y personas cruzan el Atlántico.","Pólvora y ejércitos permanentes: la revolución militar fortalece al Estado.","Imperios otomano, safávida y mogol (Akbar) en su apogeo.","Japón Edo y China Qing: estabilidad y control.","Holanda: Bolsa de Ámsterdam y capitalismo comercial.","Ciencia e Ilustración desafían la autoridad tradicional."],
deb:["¿Fue 1492 un «descubrimiento», un encuentro o una invasión?","Ejecutar a Carlos I: ¿justicia del Parlamento o acto revolucionario ilegítimo?","La Ilustración defendía la razón y la libertad, pero convivió con la esclavitud. ¿Cómo se explica?"],
det:[["La Reforma","Lutero rompe con Roma y abre siglo y medio de guerras de religión."],["Esclavitud colonial","Las plantaciones dependían del suministro de africanos esclavizados."],["Revolución científica","Copérnico, Kepler, Galileo y Newton cambian la visión del universo."]]},
{id:"s5",tab:"5 · Sociedades",era:"1776 – 1914",title:"Sociedades cambiantes",
lead:"Revoluciones políticas e industriales, nacionalismo, imperialismo, migraciones y nuevos derechos.",
tl:[["1776","Declaración de Independencia de EE. UU.: «todos los hombres son creados iguales»."],["1789","Revolución francesa."],["1804–1815","Napoleón emperador; guerras napoleónicas."],["1810–1825","Independencias en América Latina."],["c. 1760–1840","Revolución industrial."],["1833","El Imperio británico abole la esclavitud (en el libro, auge del abolicionismo)."],["1839–1842","Primera guerra del Opio: declive de China imperial."],["1848","Revoluciones y movimientos obreros en Europa."],["1859","Darwin publica El origen de las especies."],["1861–1865","Guerra de Secesión en EE. UU."],["1868","Restauración Meiji: Japón se moderniza."],["1884–1885","Conferencia de Berlín: reparto de África."],["1893","Nueva Zelanda, primer país con voto femenino."]],
key:["Las ideas de igualdad y soberanía popular transforman el orden monárquico.","La industrialización cambia trabajo, ciudades y clases sociales.","Nacionalismo: unificación de Italia y Alemania; tensiones en imperios multiétnicos.","Imperialismo: Gran Bretaña en India, reparto de África, apertura forzada de China.","Migraciones masivas y crecimiento demográfico."],
deb:["La Revolución francesa proclamó derechos universales y luego el Terror. ¿Se puede separar lo uno de lo otro?","¿La revolución industrial fue progreso o explotación? ¿Para quién?","¿Qué explica que Japón se modernizara y China no?"],
det:[["Independencia latinoamericana","Detonada por la invasión napoleónica de la península Ibérica en 1807–1808."],["Revolución industrial","Máquina de vapor, ferrocarril y fábrica transforman la economía."],["Sufragio femenino","Movimientos como las sufragistas británicas consiguen el voto tras décadas de lucha."]]},
{id:"s6",tab:"6 · Contemporáneo",era:"1914 – presente",title:"El mundo contemporáneo",
lead:"Guerras mundiales, totalitarismos, guerra fría, descolonización, globalización y revolución digital.",
tl:[["1914–1918","Primera Guerra Mundial."],["1917","Revolución de Octubre en Rusia."],["1919","Tratado de Versalles: «un armisticio para veinte años»."],["1929","Crac de Wall Street y Gran Depresión."],["1933","Incendio del Reichstag; consolidación del nazismo."],["1939","Invasión alemana de Polonia: Segunda Guerra Mundial."],["1942","Conferencia de Wannsee: la «solución final»."],["1947–1948","Independencia y división de India; fundación de Israel; puente aéreo de Berlín."],["1956–1957","Crisis de Suez; Ghana independiente; Sputnik."],["1962","Crisis de los misiles de Cuba."],["1963","Marcha sobre Washington: «Tengo un sueño»."],["1989","Cae el Muro de Berlín."],["1990","Mandela es liberado."],["2001","Atentados del 11-S."],["2008","Crisis financiera mundial."]],
key:["Versalles y la crisis de 1929 alimentan el fascismo y el nazismo.","La Segunda Guerra Mundial y el Holocausto marcan un antes y un después moral.","Guerra fría: dos bloques, carrera nuclear y espacial, guerras periféricas (Corea, Vietnam, Cuba).","Descolonización en Asia y África; conflictos en Oriente Próximo.","Derechos civiles, 1968 y movimientos sociales.","Globalización, tecnologías de la información y desigualdad."],
deb:["¿Pudo evitarse la Segunda Guerra Mundial con un Versalles distinto?","La guerra fría no tuvo guerra directa entre superpotencias. ¿Fue la disuasión nuclear lo que lo impidió?","¿La globalización redujo o aumentó la desigualdad? ¿Qué muestra la crisis de 2008?","¿Cómo debe responder una democracia al terrorismo sin renunciar a sus libertades?"],
det:[["Holocausto","Persecución creciente de los judíos y exterminio sistemático; Wannsee (1942) coordina la «solución final»."],["Guerra fría","Tras 1947, la doctrina Truman busca contener al comunismo."],["Caída del comunismo","Solidaridad en Polonia, cadena humana en el Báltico, Muro de Berlín (1989)."]]},
{id:"quiz",tab:"Autoevaluación",era:"Repaso",title:"Pon a prueba lo aprendido",
lead:"Intenta responder antes de tocar «Ver respuesta».",
quiz:[
["¿Qué significa «historia» en griego y quién acuñó la palabra?","«Investigación»; la acuñó Heródoto."],
["¿Qué cambió con la revolución neolítica?","Se pasó de cazar y recolectar a cultivar y domesticar animales, con asentamientos estables, mayor población y primeras ciudades."],
["¿Qué fue el código de Hammurabi (c. 1780 a. C.)?","Un conjunto de leyes escritas del rey babilonio para llevar justicia a la tierra."],
["¿Qué efecto tuvo la muerte de Alejandro Magno?","Sus generales lucharon entre sí y acabaron formando tres reinos helenísticos."],
["¿Qué ocurrió en el puente Milvio (312)?","Constantino venció a Majencio tras una visión cristiana («con este signo vencerás»); abrió la puerta a la expansión del cristianismo."],
["¿Por qué es importante Bagdad (762)?","Se convirtió en capital de la edad de oro islámica, con enorme desarrollo de ciencia, medicina y filosofía que luego llegó a Europa."],
["¿Qué estableció la Carta Magna (1215)?","Que todos, incluido el rey, deben cumplir la ley."],
["¿Qué fue el intercambio colombino?","El tráfico de plantas, animales, personas y enfermedades entre América y Eurasia tras 1492."],
["¿Qué desató la Reforma (1517)?","Las 95 tesis de Lutero contra la corrupción de la Iglesia."],
["¿Por qué estalla la Revolución francesa de 1789?","Por la crisis del Antiguo Régimen: los Estados Generales, el tercer estado forma la Asamblea Nacional y se desmorona el poder absoluto."],
["¿Qué consecuencias tuvo el crac de 1929?","La Gran Depresión: desempleo masivo, crisis mundial y terreno fértil para el fascismo."],
["¿Qué marcó la caída del Muro de Berlín (1989)?","El colapso del comunismo soviético y el fin de la guerra fría."]
],det:[],tl:[],key:[],deb:[]}
];
const tabs=document.getElementById('tabs'),app=document.getElementById('app');
const esc=s=>s.replace(/[&<>]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));
S.forEach((s,i)=>{
 const b=document.createElement('button');b.textContent=s.tab;b.onclick=()=>show(s.id);b.dataset.id=s.id;tabs.appendChild(b);
 const d=document.createElement('section');d.className='sec';d.id=s.id;
 let h=`<div class="era">${esc(s.era)}</div><h2>${esc(s.title)}</h2><div class="card lead">${esc(s.lead)}</div>`;
 if(s.tl.length) h+=`<h3>Fechas clave</h3><ul class="tl">${s.tl.map(t=>`<li><b>${esc(t[0])}</b><span>${esc(t[1])}</span></li>`).join('')}</ul>`;
 if(s.key.length) h+=`<h3>Ideas para recordar</h3><div class="card"><ul class="k">${s.key.map(k=>`<li>${esc(k)}</li>`).join('')}</ul></div>`;
 if(s.det.length) h+=`<h3>Para profundizar</h3>${s.det.map(x=>`<details><summary>${esc(x[0])}</summary><div>${esc(x[1])}</div></details>`).join('')}`;
 if(s.deb.length) h+=`<h3>Preguntas para el debate</h3>${s.deb.map(q=>`<div class="q">${esc(q)}</div>`).join('')}`;
 if(s.quiz) h+=`<div class="quiz">${s.quiz.map((q,j)=>`<div class="card"><b>${j+1}. ${esc(q[0])}</b><br><button onclick="this.nextElementSibling.classList.toggle('on')">Ver respuesta</button><div class="ans">${esc(q[1])}</div></div>`).join('')}</div>`;
 d.innerHTML=h;app.appendChild(d);
});
function show(id){
 document.querySelectorAll('.sec').forEach(e=>e.classList.toggle('on',e.id===id));
 document.querySelectorAll('nav button').forEach(e=>e.classList.toggle('on',e.dataset.id===id));
 try{history.replaceState(null,'','#'+id)}catch(e){}
 window.scrollTo(0,0);
}
const h=(location.hash||'').slice(1);
show(S.some(s=>s.id===h)?h:'intro');
</script>
</body>
</html>
