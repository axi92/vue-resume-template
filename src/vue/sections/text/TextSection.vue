<template>
  <SectionTemplate :section-data="props.sectionData">
    <!-- Title -->
    <h1 class="cover-title display-1" v-html="coverTitle" />
    <!-- Divider -->
    <!-- <hr class="solid-divider ms-1 me-1"> -->

    <!-- Info Items -->
    <!-- <InlineList class="info-list" :items="props.sectionData.content['items']['contactListItems']"/> -->

    <!-- Paragraphs -->
    <!-- <p class="test-normal lead" v-html="props.sectionData.content['locales']['paragraph']"></p> -->
    <!-- Iterate over the array of paragraphs -->
    <!-- ABOUT ME -->
    <span v-if="sectionData.content['id'] == 'aboutme'">
      <p v-if="sectionData.content['locales']['paragraph']" class="fs-6"
        v-for="(paragraph, index) in sectionData.content['locales']['paragraph']" :key="index">
        {{ paragraph }}
      </p>
    </span>

    <!-- SERVICES -->
    <span v-if="sectionData.content['locales']['title_provide']">
      <h3>
        {{ sectionData.content['locales']['title_provide'] }}
      </h3>
      <li class="fs-6" v-for="(item, index) in sectionData.content['locales']['provide']" :key="index">{{ item }}</li>
    </span>
    <br>
    <span v-if="sectionData.content['locales']['title_specializations']">
      <h3>
        {{ sectionData.content['locales']['title_specializations'] }}
      </h3>
      <li class="fs-6" v-for="(item, index) in sectionData.content['locales']['specialize']" :key="index">{{ item }}
      </li>
    </span>

    <!-- How Sessions Work -->
    <span v-if="sectionData.content['id'] == 'sessions'">
      <p v-if="sectionData.content['locales']['paragraph']" class="fs-6"
        v-for="(paragraph, index) in sectionData.content['locales']['paragraph']" :key="index">
        {{ paragraph }}
      </p>
    </span>

    <!-- Price -->
    <span v-if="sectionData.content['id'] == 'price'">
      <Card :locales="props.sectionData.content['locales']" :price="props.sectionData.content['price']"></Card>
      <p class="fs-6">
        {{ sectionData.content['locales'].disclamer }}
        {{ sectionData.content['locales'].insuranceProviderInfo }}
        {{ sectionData.content['locales'].reservations }}
        {{ sectionData.content['locales'].cancellation }}
        <br><br>
        {{ sectionData.content['locales'].payment }}
      </p>
    </span>

    <!-- Psychological Counseling -->
    <span v-if="sectionData.content['id'] == 'counselling'">
      <p v-if="sectionData.content['locales']['paragraph']" class="fs-6"
        v-for="(paragraph, index) in sectionData.content['locales']['paragraph']" :key="index">
        {{ paragraph }}
      </p>
    </span>

    <!-- Hypnosis -->
    <span v-if="sectionData.content['id'] == 'hypnosis'">
      <p v-if="sectionData.content['locales']['paragraph']" class="fs-6"
        v-for="(paragraph, index) in sectionData.content['locales']['paragraph']" :key="index">
        {{ paragraph }}
      </p>
    </span>
    <li class="fs-6" v-for="(item, index) in sectionData.content['locales']['problems']" :key="index">{{ item }}
    </li>

    <!-- Logotherapy and Existential Analysis  -->
    <span v-if="sectionData.content['id'] == 'logotherapy'">
      <p v-if="sectionData.content['locales']['paragraph']" class="fs-6"
        v-for="(paragraph, index) in sectionData.content['locales']['paragraph']" :key="index">
        {{ paragraph }}
      </p>
    </span>

    <!-- Somatic Experiencing -->
    <span v-if="sectionData.content['id'] == 'somatic_experiencing'">
      <p v-if="sectionData.content['locales']['paragraph']" class="fs-6"
        v-for="(paragraph, index) in sectionData.content['locales']['paragraph']" :key="index" v-html="paragraph">
      </p>
    </span>

    <!-- Review -->
    <span v-if="sectionData.content['id'] == 'review'">
      <Review></Review>
    </span>

  </SectionTemplate>
</template>

<script setup>
import SectionTemplate from "../_templates/SectionTemplate.vue"
import { computed } from "vue"
import { useData } from "../../../composables/data.js"
import { useNavigation } from "../../../composables/navigation.js"
import Card from "../../widgets/Card.vue"
import Review from "../../widgets/Review.vue"

const data = useData()
const navigation = useNavigation()

/**
 * @property {Object} sectionData
 */
const props = defineProps({
  sectionData: Object
})

/**
 * @type {ComputedRef<String>}
 */
const coverTitle = computed(() => {
  if (navigation.isAllAtOnceMode()) {
    return props.sectionData.content['locales']['welcome']
  }
  else {
    return props.sectionData.content['locales']['welcomeShort']
  }
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

.cover-title {
  margin-bottom: 1rem;
  text-transform: uppercase;
  font-weight: bold;
}

.solid-divider {
  @include media-breakpoint-up($navigation-sidebar-breakpoint) {
    display: none;
  }
}

.info-list {
  @include generate-dynamic-styles-with-hash((xxxl: (margin-bottom: 2.5rem),
      lg: (margin-bottom: 2rem),
      md: (margin-bottom: 1.2rem)))
}
</style>