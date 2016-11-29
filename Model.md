le module c'est le directeur dans l'application, c'est lui qui connaît tous ceux qui vivent dans le site, vous savez que Angular2 fonctionne en composant ? alors sans la permission du Module aucun composant ne peut fonctionner!!

Dans la dérictive NgModule on définit tous les composants que contient notre application, comme suit: 

import { HomeComponent } from './home/index'; // sans oublié d'importer chaque composant à déclarer dessous

@NgModule({
    declarations: [
        AppComponent,         //là on dit que notre application va contenir 3 composants connus sous les noms indiqués
        AlertComponent,       //
        HomeComponent         //
        ]
    ...