<template>
  <ion-page>
    <ion-content class="ion-padding" color="light">

      <div class="refresh-container">
        <ion-button color="primary" @click="fetchData" :disabled="loading">
          {{ loading ? 'Memuat...' : 'Refresh'}}
        </ion-button>
      </div>

      <div v-if="error" class="error-message">
        <p>{{ error }}</p>
      </div>

      <div v-if="!loading && !error" class="crypto-container">
        <div
            class="crypto-row"
            v-for="coin in dataCrypto"
            :key="coin.id"
        >
          <div class="col-rank">
            <span class="label-small">Rank</span>
            <span class="value-large">{{ coin.rank }}</span>
          </div>
          <div class="col-name">
            <span class="label-small">{{ coin.name }}</span>
            <span class="value-large">{{ coin.symbol }}</span>
          </div>
          <div class="col-price">
            <span class="label-small">USD</span>
            <span class="value-large">{{ coin.price_usd }}</span>
          </div>

        </div>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {ref, onMounted} from "vue";
import { IonContent, IonPage, IonButton } from '@ionic/vue';
import axios from "axios";

interface CryptoItem {
  id: string;
  rank: number;
  name: string;
  symbol: string;
  price_usd: string;
}

const dataCrypto = ref<CryptoItem[]>([]);
const loading = ref(false);
const error = ref<string | null>(null);

const fetchData = async () => {
  loading.value = true;
  error.value = null;

  try {
    const response = await axios.get('https://api.coinlore.net/api/tickers/');
    dataCrypto.value = response.data.data;
  } catch (err) {
    console.error("Gagal memuat data: ", err);
    error.value = "Terjadi kesalahan saat get data API";
  } finally {
    loading.value = false;
  }
}

onMounted( () => {
  fetchData()
})

</script>

<style scoped>

.refresh-container {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  margin-top: 10px;
}

.crypto-container {
  background-color: #fdf5d3;
  border: 1px solid #e0d8b6;
  border-radius: 4px;
  overflow: hidden;
}

.crypto-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #e5c07b;
}

.crypto-row:last-child {
  border-bottom: none;
}

.col-rank {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.col-name {
  flex: 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.col-price {
  flex: 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.label-small {
  font-size: 12px;
  color: #333;
  margin-bottom: 4px;
}

.value-large {
  font-size: 18px;
  font-weight: 500;
  color: #000;
}

.error-message {
  text-align: center;
  color: red;
  font-weight: bold;
}

</style>
