<template>
  <header>
    <h2>Gestion des droits de création des réserves et charges au permis d'habiter / utiliser</h2>
    <div class="instructions">
      L'employé choisi doit faire partie de l'unité choisie.<br>
      Exception pour l'unité OPC-Architecture, on peut choisir un employe de OPC-Administratif.<br>
      L'ajout et suppression dans le groupe de sécurité AffExTrvEtapeFTReserveGestion est gérée avec cette interface
    </div>
  </header>

  <main>
    <div id="app">
      <div v-if="lesData.messageErreur != ''" id="divErreur">{{ lesData.messageErreur }}</div>
      <div><UserInformation groupeSecurite="GoelandManager"></UserInformation></div>
      <div v-if="lesData.bInGroupe == 0">Utilisation autoris&eacute;e uniquement aux membres du groupe {{ lesData.groupeSecurite }}</div>
      <div v-if="lesData.bInGroupe == 1" class="flex-container">
        <div>
          <UnitesOrgListe></UnitesOrgListe>
        </div>
         <div>
            <EmployesUtilisationListe></EmployesUtilisationListe>
        </div>
        <div>
            <EmployesListe></EmployesListe>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup lang="ts">
// @ts-ignore -- Vue SFC module declarations are not available in this project's TypeScript configuration.
import UserInformation from '@/components/UserInformation.vue'
// @ts-ignore -- Vue SFC module declarations are not available in this project's TypeScript configuration.
import UnitesOrgListe from '@/components/UnitesOrgListe.vue'
// @ts-ignore -- Vue SFC module declarations are not available in this project's TypeScript configuration.
import EmployesUtilisationListe from '@/components/EmployesCreationListe.vue'
// @ts-ignore -- Vue SFC module declarations are not available in this project's TypeScript configuration.
import EmployesListe from '@/components/EmployesListe.vue'
// @ts-ignore -- The JavaScript Pinia store does not have a TypeScript declaration in this project.
import { data } from '@/stores/data.js'
const lesData = data()

</script>

<style scoped>
.instructions {
  margin: 0.5rem 0 1rem;
  font-size: 1rem;
  font-weight: normal;
  line-height: 1.5;
}
</style>
