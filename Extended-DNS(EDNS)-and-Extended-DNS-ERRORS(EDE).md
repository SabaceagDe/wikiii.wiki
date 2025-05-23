<html>
<body>
<!--StartFragment--><h1 data-start="279" data-end="329">Extended DNS (EDNS) et Extended DNS Errors (EDE)</h1>
<h2 data-start="331" data-end="346">Introduction</h2>
<p data-start="348" data-end="784">Le <strong data-start="351" data-end="379">Domain Name System (DNS)</strong> est un composant fondamental d’Internet. Il permet de traduire les noms de domaine lisibles par les humains (comme <code data-start="495" data-end="512">www.example.com</code>) en adresses IP utilisées par les machines pour communiquer.<br data-start="573" data-end="576">
Cependant, la version originale du DNS, conçue dans les années 1980, présente plusieurs limitations qui posent problème aujourd’hui, notamment en matière de sécurité, de performance et de gestion des erreurs.</p>
<p data-start="786" data-end="894">Pour répondre à ces enjeux, des extensions du protocole DNS ont été introduites. Les deux principales sont :</p>
<ul data-start="896" data-end="1072">
<li data-start="896" data-end="987">
<p data-start="898" data-end="987"><strong data-start="898" data-end="937">EDNS (Extension Mechanisms for DNS)</strong> : pour augmenter les capacités techniques du DNS.</p>
</li>
<li data-start="988" data-end="1072">
<p data-start="990" data-end="1072"><strong data-start="990" data-end="1019">EDE (Extended DNS Errors)</strong> : pour offrir des messages d’erreurs plus détaillés.</p>
</li>
</ul>
<hr data-start="1074" data-end="1077">
<h2 data-start="1079" data-end="1109">1. Limites du DNS classique</h2>
<p data-start="1111" data-end="1179">Le protocole DNS de base présente plusieurs contraintes techniques :</p>
<ul data-start="1181" data-end="1447">
<li data-start="1181" data-end="1253">
<p data-start="1183" data-end="1253">Utilisation du protocole <strong data-start="1208" data-end="1215">UDP</strong>, limité à <strong data-start="1226" data-end="1240">512 octets</strong> par message.</p>
</li>
<li data-start="1254" data-end="1346">
<p data-start="1256" data-end="1346">Fonctionnement simple : le client fait une requête, le serveur répond avec une adresse IP.</p>
</li>
<li data-start="1347" data-end="1447">
<p data-start="1349" data-end="1447">Codes d’erreurs très <strong data-start="1370" data-end="1384">génériques</strong> (<code data-start="1386" data-end="1396">SERVFAIL</code>, <code data-start="1398" data-end="1408">NXDOMAIN</code>, etc.), peu utiles pour le diagnostic.</p>
</li>
</ul>
<p data-start="1449" data-end="1537">Ces limitations deviennent problématiques avec l’arrivée de nouvelles exigences, comme :</p>
<ul data-start="1539" data-end="1721">
<li data-start="1539" data-end="1603">
<p data-start="1541" data-end="1603">La validation de l’authenticité des réponses DNS (<strong data-start="1591" data-end="1601">DNSSEC</strong>).</p>
</li>
<li data-start="1604" data-end="1644">
<p data-start="1606" data-end="1644">La gestion de gros volumes de données.</p>
</li>
<li data-start="1645" data-end="1721">
<p data-start="1647" data-end="1721">La nécessité d’un <strong data-start="1665" data-end="1691">diagnostic plus précis</strong> en cas d’échec de résolution.</p>
</li>
</ul>
<hr data-start="1723" data-end="1726">
<h2 data-start="1728" data-end="1769">2. EDNS (Extension Mechanisms for DNS)</h2>
<h3 data-start="1771" data-end="1784">Objectifs</h3>
<p data-start="1786" data-end="1976"><strong data-start="1786" data-end="1794">EDNS</strong>, standardisé initialement dans la <strong data-start="1829" data-end="1841">RFC 2671</strong> puis mis à jour par la <strong data-start="1865" data-end="1877">RFC 6891</strong>, vise à étendre les fonctionnalités du DNS tout en restant compatible avec les serveurs existants.</p>
<h3 data-start="1978" data-end="1996">Fonctionnement</h3>
<p data-start="1998" data-end="2096">EDNS introduit un <strong data-start="2016" data-end="2045">pseudo-enregistrement OPT</strong> dans les messages DNS. Celui-ci permet notamment :</p>
<ul data-start="2098" data-end="2385">
<li data-start="2098" data-end="2182">
<p data-start="2100" data-end="2182">D’<strong data-start="2102" data-end="2134">augmenter la taille maximale</strong> des messages DNS (jusqu’à 4096 octets ou plus).</p>
</li>
<li data-start="2183" data-end="2290">
<p data-start="2185" data-end="2290">D’<strong data-start="2187" data-end="2226">ajouter des options supplémentaires</strong>, utiles pour la sécurité, la confidentialité ou la performance.</p>
</li>
<li data-start="2291" data-end="2385">
<p data-start="2293" data-end="2385">De <strong data-start="2296" data-end="2331">maintenir la rétrocompatibilité</strong> avec les serveurs qui ne prennent pas EDNS en charge.</p>
</li>
</ul>
<h3 data-start="2387" data-end="2407">Exemples d’usage</h3>
<ul data-start="2409" data-end="2630">
<li data-start="2409" data-end="2460">
<p data-start="2411" data-end="2460"><strong data-start="2411" data-end="2421">DNSSEC</strong> : transport des signatures numériques.</p>
</li>
<li data-start="2461" data-end="2553">
<p data-start="2463" data-end="2553"><strong data-start="2463" data-end="2485">EDNS Client Subnet</strong> : localisation des réponses DNS selon la position de l’utilisateur.</p>
</li>
<li data-start="2554" data-end="2630">
<p data-start="2556" data-end="2630"><strong data-start="2556" data-end="2585">Extended DNS Errors (EDE)</strong> : inclusion de messages d’erreurs détaillés.</p>
</li>
</ul>
<h3 data-start="2632" data-end="2672">Intérêt pour l’administration réseau</h3>
<ul data-start="2674" data-end="2828">
<li data-start="2674" data-end="2739">
<p data-start="2676" data-end="2739">Activation de <strong data-start="2690" data-end="2718">fonctionnalités avancées</strong> (DNSSEC, DoH, DoT…).</p>
</li>
<li data-start="2740" data-end="2780">
<p data-start="2742" data-end="2780">Amélioration du <strong data-start="2758" data-end="2779">diagnostic réseau</strong>.</p>
</li>
<li data-start="2781" data-end="2828">
<p data-start="2783" data-end="2828">Compatibilité avec les services DNS modernes.</p>
</li>
</ul>
<hr data-start="2830" data-end="2833">
<h2 data-start="2835" data-end="2866">3. EDE (Extended DNS Errors)</h2>
<h3 data-start="2868" data-end="2881">Objectifs</h3>
<p data-start="2883" data-end="2962">Dans le DNS classique, les messages d’erreur sont peu explicites. Par exemple :</p>
<ul data-start="2964" data-end="3106">
<li data-start="2964" data-end="3015">
<p data-start="2966" data-end="3015"><code data-start="2966" data-end="2976">SERVFAIL</code> : erreur côté serveur, sans précision.</p>
</li>
<li data-start="3016" data-end="3064">
<p data-start="3018" data-end="3064"><code data-start="3018" data-end="3027">REFUSED</code> : requête rejetée, sans explication.</p>
</li>
<li data-start="3065" data-end="3106">
<p data-start="3067" data-end="3106"><code data-start="3067" data-end="3077">NXDOMAIN</code> : nom de domaine inexistant.</p>
</li>
</ul>
<p data-start="3108" data-end="3185">Ces réponses ne permettent pas d’identifier clairement l’origine du problème.</p>
<h3 data-start="3187" data-end="3205">Fonctionnement</h3>
<p data-start="3207" data-end="3360">Décrit dans la <strong data-start="3222" data-end="3234">RFC 8914</strong>, <strong data-start="3236" data-end="3243">EDE</strong> est une extension d’EDNS qui ajoute un champ contenant des <strong data-start="3303" data-end="3337">codes d’erreurs plus détaillés</strong> dans les messages DNS.</p>
<p data-start="3362" data-end="3433">Ces erreurs sont encapsulées dans l’enregistrement OPT et comprennent :</p>
<ul data-start="3435" data-end="3566">
<li data-start="3435" data-end="3498">
<p data-start="3437" data-end="3498">Un <strong data-start="3440" data-end="3458">code numérique</strong> décrivant la nature exacte de l’erreur.</p>
</li>
<li data-start="3499" data-end="3566">
<p data-start="3501" data-end="3566">Un <strong data-start="3504" data-end="3525">message optionnel</strong> en texte clair pour plus d’informations.</p>
</li>
</ul>
<h3 data-start="3568" data-end="3593">Exemples de codes EDE</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Code | Signification | Description
-- | -- | --
1 | Other | Erreur non spécifiée
3 | Stale Answer | Réponse périmée
6 | DNSSEC Bogus | Échec de validation DNSSEC
15 | Blocked | Domaine bloqué par une politique locale
16 | Censored | Domaine bloqué par une autorité externe
23 | Network Error | Erreur réseau empêchant la résolution

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<h3 data-start="4427" data-end="4440">Avantages</h3>
<ul data-start="4442" data-end="4583">
<li data-start="4442" data-end="4491">
<p data-start="4444" data-end="4491"><strong data-start="4444" data-end="4465">Diagnostic précis</strong> pour les administrateurs.</p>
</li>
<li data-start="4492" data-end="4538">
<p data-start="4494" data-end="4538"><strong data-start="4494" data-end="4514">Réaction adaptée</strong> des outils automatisés.</p>
</li>
<li data-start="4539" data-end="4583">
<p data-start="4541" data-end="4583"><strong data-start="4541" data-end="4557">Transparence</strong> pour l’utilisateur final.</p>
</li>
</ul>
<hr data-start="4585" data-end="4588">
<h2 data-start="4590" data-end="4616">4. Cas d’usage concrets</h2>
<ul data-start="4618" data-end="5050">
<li data-start="4618" data-end="4767">
<p data-start="4620" data-end="4767"><strong data-start="4620" data-end="4630">DNSSEC</strong> : sans EDNS, les signatures ne peuvent pas être transmises. EDNS les rend possibles, et EDE permet d’indiquer les erreurs de validation.</p>
</li>
<li data-start="4768" data-end="4922">
<p data-start="4770" data-end="4922"><strong data-start="4770" data-end="4793">Filtrage de contenu</strong> : un serveur DNS peut bloquer certains domaines. Avec EDE, il peut signaler la raison exacte du blocage (<code data-start="4899" data-end="4908">Blocked</code>, <code data-start="4910" data-end="4920">Censored</code>).</p>
</li>
<li data-start="4923" data-end="5050">
<p data-start="4925" data-end="5050"><strong data-start="4925" data-end="4945">Problèmes réseau</strong> : au lieu d’un <code data-start="4961" data-end="4971">SERVFAIL</code> générique, un message comme <code data-start="5000" data-end="5015">Network Error</code> est plus utile pour le diagnostic.</p>
</li>
</ul>
<hr data-start="5052" data-end="5055">
<h2 data-start="5057" data-end="5082">5. Limites et adoption</h2>
<ul data-start="5084" data-end="5420">
<li data-start="5084" data-end="5191">
<p data-start="5086" data-end="5191"><strong data-start="5086" data-end="5114">Compatibilité incomplète</strong> : tous les serveurs et clients ne prennent pas encore en charge EDNS et EDE.</p>
</li>
<li data-start="5192" data-end="5311">
<p data-start="5194" data-end="5311"><strong data-start="5194" data-end="5228">Risques de fuite d’information</strong> : certains codes EDE peuvent révéler des politiques internes (filtrage, censure…).</p>
</li>
<li data-start="5312" data-end="5420">
<p data-start="5314" data-end="5420"><strong data-start="5314" data-end="5334">Interopérabilité</strong> : certains équipements (ex. firewalls) peuvent bloquer ou modifier les messages EDNS.</p>
</li>
</ul>
<hr data-start="5422" data-end="5425">
<h2 data-start="5427" data-end="5440">Conclusion</h2>
<p data-start="5442" data-end="5557">Les extensions <strong data-start="5457" data-end="5465">EDNS</strong> et <strong data-start="5469" data-end="5476">EDE</strong> représentent des évolutions essentielles du DNS moderne.<br data-start="5533" data-end="5536">
Elles permettent de :</p>
<ul data-start="5559" data-end="5771">
<li data-start="5559" data-end="5623">
<p data-start="5561" data-end="5623">Transmettre des messages plus volumineux et riches en options.</p>
</li>
<li data-start="5624" data-end="5694">
<p data-start="5626" data-end="5694">Fournir des messages d’erreur <strong data-start="5656" data-end="5693">clairs, détaillés et exploitables</strong>.</p>
</li>
<li data-start="5695" data-end="5771">
<p data-start="5697" data-end="5771">Améliorer la <strong data-start="5710" data-end="5722">sécurité</strong>, la <strong data-start="5727" data-end="5742">performance</strong>, et le <strong data-start="5750" data-end="5770">dépannage réseau</strong>.</p>
</li>
</ul>
<p data-start="5773" data-end="5910">Pour un administrateur réseau, leur compréhension et leur mise en œuvre sont devenues incontournables dans le contexte actuel d’Internet.</p>
<hr data-start="5912" data-end="5915">
<h2 data-start="5917" data-end="5930">Références</h2>
<ul data-start="5932" data-end="6213">
<li data-start="5932" data-end="5985">
<p data-start="5934" data-end="5985">RFC 6891 – Extension Mechanisms for DNS (EDNS(0))</p>
</li>
<li data-start="5986" data-end="6026">
<p data-start="5988" data-end="6026">RFC 8914 – Extended DNS Errors (EDE)</p>
</li>
<li data-start="6027" data-end="6071">
<p data-start="6029" data-end="6071">Wikipedia – Extension Mechanisms for DNS</p>
</li>
<li data-start="6072" data-end="6126">
<p data-start="6074" data-end="6126">Myra Security – DNS: définition, fonction, risques</p>
</li>
<li data-start="6127" data-end="6213">
<p data-start="6129" data-end="6213">RIPE Labs – Extended DNS Errors: Unlocking the Full Potential of DNS Troubleshooting</p></li></ul><!--EndFragment-->
</body>
</html>