<script lang="ts">
  import type { PetId, PetState } from '../types'
  import CatPet from './CatPet.svelte'
  import DogPet from './DogPet.svelte'
  import ElephantPet from './ElephantPet.svelte'
  import PandaPet from './PandaPet.svelte'
  import MousePet from './MousePet.svelte'
  import DeerPet from './DeerPet.svelte'

  export let pet: PetId = 'cat'
  export let state: PetState = 'idle'
  export let size = 120
  export let customPetDataUrl: string | undefined = undefined
</script>

{#if pet === 'custom' && customPetDataUrl}
  <img
    src={customPetDataUrl}
    alt="Custom desktop pet"
    style="width: {size}px; height: {size}px; object-fit: contain; display: block; border-radius: 14px;"
  />
{:else if pet === 'dog'}
  <DogPet {state} {size} />
{:else if pet === 'elephant'}
  <ElephantPet {state} {size} />
{:else if pet === 'panda'}
  <PandaPet {state} {size} />
{:else if pet === 'mouse'}
  <MousePet {state} {size} />
{:else if pet === 'deer'}
  <DeerPet {state} {size} />
{:else}
  <CatPet {state} {size} />
{/if}
