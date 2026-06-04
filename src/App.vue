<script setup>
import { ref } from 'vue'
import OrderDialog from './components/OrderDialog.vue'

const drawer = ref(false)
const orderOpen = ref(false)
const snackbar = ref(false)
const snackbarText = ref('')

const navLinks = [
  { title: 'Услуги', href: '#services' },
  { title: 'Флот', href: '#fleet' },
  { title: 'Как это работает', href: '#how' },
  { title: 'О нас', href: '#about' },
]

const heroStats = [
  { value: '15', label: 'минут среднее время', color: 'primary' },
  { value: '24/7', label: 'Без выходных', color: undefined },
  { value: '100%', label: 'AWD в любую погоду', color: 'accent' },
]

const services = [
  {
    icon: 'mdi-food',
    color: 'orange',
    title: 'Еда и напитки',
    text: 'Из ресторанов, кафе, магазинов. Горячее останется горячим благодаря термобоксам STI.',
    items: ['Макдоналдс, KFC, Суши', 'Продукты из Пятерочки', 'Алкоголь (18+)'],
  },
  {
    icon: 'mdi-package-variant-closed',
    color: 'info',
    title: 'Посылки и грузы',
    text: 'Документы, цветы, мелкий груз до 150 кг. Полная страховка.',
    items: ['Wildberries / Ozon', 'Цветы и подарки', 'Междугородние перевозки'],
  },
  {
    icon: 'mdi-cart-outline',
    color: 'purple',
    title: 'Любой сегмент',
    text: 'Аптеки, зоомагазины, автозапчасти, электроника и даже шины.',
    items: ['Нет ограничений', 'Только скорость'],
  },
]

const fleet = [
  {
    model: 'Impreza',
    name: 'WRX STI',
    power: '320 л.с.',
    note: '0-100 за 4.8с',
    desc: 'Идеален для города. Максимальная манёвренность.',
    img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/7/7a/2011_Subaru_Impreza_WRX_STI_sedan_front_--_2011_DC.jpg/330px-2011_Subaru_Impreza_WRX_STI_sedan_front_--_2011_DC.jpg',
  },
  {
    model: 'Impreza',
    name: '22B STI',
    power: '280+ л.с.',
    note: 'Widebody легенда',
    desc: 'Эксклюзив. Широкий кузов для максимальной устойчивости.',
    img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/Subaru_Impreza_22B_STi-Version.jpg/1280px-Subaru_Impreza_22B_STi-Version.jpg',
  },
  {
    model: 'Forester',
    name: 'STI',
    power: '260 л.с.',
    note: 'Кроссовер',
    desc: 'Для больших заказов и плохих дорог. Клиренс + полный привод.',
    img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/2005_Subaru_Forester_STI_%28front%29.jpg/250px-2005_Subaru_Forester_STI_%28front%29.jpg',
  },
  {
    model: 'Legacy',
    name: 'GT',
    power: '300 л.с.',
    note: 'Седан',
    desc: 'Комфорт и скорость. Для дальних доставок.',
    img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/8/88/Subaru_Wagon_Racing.jpg/250px-Subaru_Wagon_Racing.jpg',
  },
]

const steps = [
  { title: 'Оформляете заказ', text: 'Через сайт или приложение. Укажите адрес и фото груза.' },
  { title: 'Ближайший STI стартует', text: 'Система подбирает машину с ближайшим водителем.' },
  { title: 'Получаете груз', text: 'Трекинг в реальном времени + фото доставки.' },
]

const heroImage =
  'https://upload.wikimedia.org/wikipedia/commons/8/8f/Subaru_Impreza_22B_STi-Version.jpg'

function openOrder() {
  orderOpen.value = true
}

function onOrderSubmitted() {
  snackbarText.value =
    'Заказ принят! Ближайший STI уже в пути. Номер заказа #STI-48291'
  snackbar.value = true
}

function scrollTo(hash) {
  drawer.value = false
  if (!hash || hash === '#') return
  const el = document.querySelector(hash)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <v-app>
    <v-app-bar flat color="rgba(0,0,0,0.85)" class="border-b border-red">
      <v-app-bar-nav-icon class="d-md-none" @click="drawer = !drawer" />

      <v-avatar color="primary" size="40" class="ms-2">
        <span class="font-weight-black text-body-2">STI</span>
      </v-avatar>
      <v-app-bar-title class="title-font font-weight-black text-h5">
        STI RUSH
      </v-app-bar-title>

      <v-spacer />

      <v-btn
        v-for="link in navLinks"
        :key="link.href"
        variant="text"
        class="d-none d-md-inline-flex"
        @click="scrollTo(link.href)"
      >
        {{ link.title }}
      </v-btn>

      <v-btn
        href="tel:+79991234567"
        variant="tonal"
        prepend-icon="mdi-phone"
        class="d-none d-sm-inline-flex me-2"
      >
        +7 (999) 123-45-67
      </v-btn>

      <v-btn color="primary" prepend-icon="mdi-lightning-bolt" @click="openOrder">
        Заказать
      </v-btn>
    </v-app-bar>

    <v-navigation-drawer v-model="drawer" temporary location="right">
      <v-list nav>
        <v-list-item
          v-for="link in navLinks"
          :key="link.href"
          :title="link.title"
          @click="scrollTo(link.href)"
        />
        <v-divider class="my-2" />
        <v-list-item
          href="tel:+79991234567"
          prepend-icon="mdi-phone"
          title="+7 (999) 123-45-67"
        />
      </v-list>
    </v-navigation-drawer>

    <v-main>
      <!-- Hero -->
      <v-parallax :src="heroImage" height="100vh" class="hero-parallax">
        <div class="hero-overlay d-flex align-center fill-height">
          <v-container class="py-16">
            <v-row>
              <v-col cols="12" md="8" lg="7">
                <v-chip
                  color="primary"
                  variant="flat"
                  prepend-icon="mdi-circle"
                  class="mb-6 text-uppercase"
                  size="small"
                >
                  Доставка быстрее, чем WRX STI
                </v-chip>

                <h1 class="text-h2 text-md-h1 font-weight-black title-font mb-6">
                  ДОСТАВКА НА
                  <span class="text-primary">SUBARU</span>
                </h1>

                <p class="text-h6 text-medium-emphasis mb-8">
                  Еда, посылки, продукты, документы и многое другое. Наши STI, WRX и
                  Forester доставят молниеносно.
                </p>

                <div class="d-flex flex-wrap ga-4 mb-12">
                  <v-btn
                    color="primary"
                    size="x-large"
                    prepend-icon="mdi-send"
                    @click="openOrder"
                  >
                    Оформить заказ
                  </v-btn>
                  <v-btn
                    size="x-large"
                    variant="outlined"
                    @click="scrollTo('#fleet')"
                  >
                    Наш флот
                    <v-icon end>mdi-arrow-right</v-icon>
                  </v-btn>
                </div>

                <v-row dense>
                  <v-col
                    v-for="stat in heroStats"
                    :key="stat.label"
                    cols="12"
                    sm="4"
                  >
                    <div
                      :class="stat.color ? `text-${stat.color}` : ''"
                      class="text-h4 font-weight-bold title-font"
                    >
                      {{ stat.value }}
                    </div>
                    <div class="text-medium-emphasis text-body-2">
                      {{ stat.label }}
                    </div>
                  </v-col>
                </v-row>
              </v-col>
            </v-row>
          </v-container>
        </div>
      </v-parallax>

      <!-- Services -->
      <v-sheet id="services" color="secondary" class="py-16">
        <v-container>
          <div class="text-center mb-12">
            <v-chip color="primary" variant="outlined" class="mb-3">ЧТО ДОСТАВЛЯЕМ</v-chip>
            <h2 class="text-h3 font-weight-black title-font">
              Любой груз • Любая точка
            </h2>
          </div>

          <v-row>
            <v-col v-for="service in services" :key="service.title" cols="12" md="4">
              <v-card class="h-100" rounded="xl" hover>
                <v-card-item>
                  <template #prepend>
                    <v-avatar :color="service.color" variant="tonal" size="56">
                      <v-icon :icon="service.icon" size="28" />
                    </v-avatar>
                  </template>
                  <v-card-title class="text-h5">{{ service.title }}</v-card-title>
                </v-card-item>
                <v-card-text class="text-medium-emphasis">
                  {{ service.text }}
                </v-card-text>
                <v-list density="compact" class="pb-4">
                  <v-list-item
                    v-for="item in service.items"
                    :key="item"
                    :title="item"
                    prepend-icon="mdi-check-circle"
                    class="text-accent"
                  />
                </v-list>
              </v-card>
            </v-col>
          </v-row>
        </v-container>
      </v-sheet>

      <!-- Fleet -->
      <v-container id="fleet" class="py-16">
        <v-row class="mb-8" align="end">
          <v-col cols="12" md="7">
            <v-chip color="primary" variant="outlined" class="mb-3">НАШ ФЛОТ</v-chip>
            <h2 class="text-h3 font-weight-black title-font">
              Спортивные машины доставки
            </h2>
          </v-col>
          <v-col cols="12" md="5">
            <p class="text-medium-emphasis">
              Каждая машина оснащена термобоксами, GPS и системой трекинга в реальном
              времени.
            </p>
          </v-col>
        </v-row>

        <v-row>
          <v-col v-for="car in fleet" :key="car.name" cols="12" sm="6" lg="3">
            <v-card rounded="xl" hover class="fleet-card h-100">
              <v-img :src="car.img" height="200" cover />
              <v-card-text>
                <div class="d-flex justify-space-between align-start">
                  <div>
                    <div class="text-primary text-caption font-weight-bold">
                      {{ car.model }}
                    </div>
                    <div class="text-h6 font-weight-bold">{{ car.name }}</div>
                  </div>
                  <div class="text-end">
                    <div class="text-accent font-weight-bold">{{ car.power }}</div>
                    <div class="text-caption text-medium-emphasis">{{ car.note }}</div>
                  </div>
                </div>
                <p class="text-medium-emphasis text-body-2 mt-3 mb-0">{{ car.desc }}</p>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-container>

      <!-- How it works -->
      <v-sheet id="how" color="secondary" class="py-16">
        <v-container>
          <h2 class="text-h3 font-weight-black title-font text-center mb-12">
            За 3 клика
          </h2>

          <v-stepper alt-labels non-linear flat color="transparent" bg-color="transparent">
            <v-stepper-header>
              <template v-for="(step, i) in steps" :key="step.title">
                <v-stepper-item
                  :value="i + 1"
                  :title="step.title"
                  :subtitle="step.text"
                  color="primary"
                  complete
                />
                <v-divider v-if="i < steps.length - 1" />
              </template>
            </v-stepper-header>
          </v-stepper>
        </v-container>
      </v-sheet>

      <!-- CTA -->
      <v-sheet class="py-16 cta-sheet" rounded="0">
        <v-container class="text-center">
          <h2 class="text-h3 text-md-h2 font-weight-black title-font mb-8">
            Готовы к максимальной скорости?
          </h2>
          <v-btn
            color="white"
            size="x-large"
            class="text-black"
            append-icon="mdi-arrow-right"
            @click="openOrder"
          >
            Запустить доставку
          </v-btn>
          <p class="text-medium-emphasis mt-6 title-font">
            Среднее время подачи — 7 минут
          </p>
        </v-container>
      </v-sheet>

      <!-- Footer -->
      <v-footer id="about" color="black" class="py-12">
        <v-container>
          <v-row>
            <v-col cols="12" md="3">
              <div class="d-flex align-center ga-3 mb-4">
                <v-avatar color="primary" size="36">
                  <span class="font-weight-bold text-caption">STI</span>
                </v-avatar>
                <span class="text-h5 font-weight-black title-font">STI RUSH</span>
              </div>
              <p class="text-medium-emphasis">Доставка на Subaru STI.</p>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <div class="text-primary text-caption font-weight-bold mb-3">СЕРВИС</div>
              <v-list density="compact" bg-color="transparent" class="pa-0">
                <v-list-item title="Тарифы" />
                <v-list-item title="Для бизнеса" />
                <v-list-item title="API для магазинов" />
              </v-list>
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <div class="text-primary text-caption font-weight-bold mb-3">КОМПАНИЯ</div>
              <v-list density="compact" bg-color="transparent" class="pa-0">
                <v-list-item title="О нас" />
                <v-list-item title="Водители" />
                <v-list-item title="Вакансии" />
              </v-list>
            </v-col>

            <v-col cols="12" md="3">
              <div class="text-primary text-caption font-weight-bold mb-3">КОНТАКТЫ</div>
              <v-btn
                href="tel:+79991234567"
                variant="text"
                class="text-h6 px-0 title-font"
              >
                +7 (999) 123-45-67
              </v-btn>
              <p class="text-medium-emphasis text-body-2">Москва и МО</p>
              <div class="d-flex ga-2 mt-4">
                <v-btn icon="mdi-telegram" variant="text" color="primary" />
                <v-btn icon="mdi-vk" variant="text" color="primary" />
              </div>
            </v-col>
          </v-row>

          <v-divider class="my-8" />

          <p class="text-center text-caption text-medium-emphasis">
            © 2026 STI RUSH. Все права защищены. Демонстрационный сайт на Vuetify.
          </p>
        </v-container>
      </v-footer>
    </v-main>

    <OrderDialog v-model="orderOpen" @submitted="onOrderSubmitted" />

    <v-snackbar v-model="snackbar" color="success" :timeout="5000" location="top">
      {{ snackbarText }}
      <template #actions>
        <v-btn variant="text" @click="snackbar = false">OK</v-btn>
      </template>
    </v-snackbar>
  </v-app>
</template>

<style>
.title-font {
  font-family: 'Roboto Mono', monospace;
}

.hero-parallax .v-img__img {
  filter: brightness(0.35);
}

.hero-overlay {
  background: linear-gradient(
    rgba(0, 0, 0, 0.75),
    rgba(0, 0, 0, 0.85)
  );
}

.cta-sheet {
  background: linear-gradient(90deg, #7f1d1d, #000 50%, #09090b);
  border-block: 4px solid rgb(var(--v-theme-primary));
}

.fleet-card {
  transition: transform 0.35s ease, box-shadow 0.35s ease;
}

.fleet-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(220, 38, 38, 0.25);
}

.border-red {
  border-bottom: 1px solid rgb(var(--v-theme-primary)) !important;
}
</style>
