Une propriété indispensable dans n'importe quelle application, angular2 la gère très bien avec des fonctionnalité pretes à manger, tout le routage de la page se gère dans app.routing.ts, exemple pour la route vers la page "Search":
avant tous un import indispensable de la biibliothèque angular2 de routage: 

﻿<code>import { Routes, RouterModule } from '@angular/router';</code>

<code>import { SearchComponent }  from './search.component'; // et comme d'ahbitude faut importer chaque composant avant de l'utiliser n'importe où dans l'application.</code>

    const appRoutes: Routes =
    
    { path: 'search',              // l'url devient http://monApp/search
    component: SearchComponent }, //  cet url fait appel au composant SearchComponent

    ];