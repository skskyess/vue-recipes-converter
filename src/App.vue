<template>
  <div>
    <section class="recipes-section">
  <h2>Recipes</h2>
  <div class="recipes">
    <div v-for="recipe in recipes" :key="recipe.id" class="recipe-card">
      <img :src="recipe.image" alt="recipe image" class="recipe-image" style="width: 200px;" />
      <h3>{{ recipe.name }}</h3>
      <p><strong>Prep Time:</strong> {{ recipe.prepTimeMinutes }} minutes</p>
      <p><strong>Cook Time:</strong> {{ recipe.cookTimeMinutes }} minutes</p>
      <p><strong>Servings:</strong> {{ recipe.servings }}</p>
      <p><strong>Calories:</strong> {{ recipe.caloriesPerServing }} per serving</p>
      <p><strong>Difficulty:</strong> {{ recipe.difficulty }}</p>
      <p><strong>Cuisine:</strong> {{ recipe.cuisine }}</p>
      <p><strong>Tags:</strong> {{ recipe.tags.join(', ') }}</p>
      <p><strong>Rating:</strong> {{ recipe.rating }} ({{ recipe.reviewCount }} reviews)</p>

      <h4>Ingredients:</h4>
      <ul>
        <li v-for="(ingredient, index) in recipe.ingredients" :key="index">{{ ingredient }}</li>
      </ul>

      <h4>Instructions:</h4>
      <ol>
        <li v-for="(instruction, index) in recipe.instructions" :key="index">{{ instruction }}</li>
      </ol>
    </div>
  </div>
</section>


    <section class="converter-section">
      <h2>Converter</h2>
      <div class="converter">
        <div class="converter-row">
          <div class="converter-section">
            <label for="amount1">Amount:</label>
            <input type="number" v-model.number="amount1" id="amount1" />
            <label for="currency1">From:</label>
            <select v-model="currency1" id="currency1">
              <option v-for="currency in Object.keys(rates)" :key="currency" :value="currency">
                {{ currency }}
              </option>
            </select>
          </div>

          <div class="converter-section">
            <label for="amount2">Converted Amount:</label>
            <input type="number" :value="convertedAmount" id="amount2" disabled />
            <label for="currency2">To:</label>
            <select v-model="currency2" id="currency2">
              <option v-for="currency in Object.keys(rates)" :key="currency" :value="currency">
                {{ currency }}
              </option>
            </select>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>

import axios from "axios";

export default {
  data() {
    return {
      recipes: [], 
      amount1: 0,
      currency1: "USD", 
      currency2: "EUR", 
      rates: {}, 
    };
  },
  async mounted() {
    await this.fetchRecipes();
    await this.updateRates();
  },
  methods: {
    async fetchRecipes() {
  try {
    const response = await axios.get("https://dummyjson.com/recipes");
    console.log(response.data); 
    this.recipes = response.data.recipes;
  } catch (error) {
    console.error("Failed to fetch recipes:", error);
  }
},
    async updateRates() {
      try {
        const response = await axios.get(
          "https://open.er-api.com/v6/latest/USD"
        );
        const allRates = response.data.rates;
        this.rates = {
          USD: allRates.USD,
          EUR: allRates.EUR,
          RUB: allRates.RUB,
          KZT: allRates.KZT,
        };
      } catch (error) {
        console.error("Failed to fetch currency rates:", error);
      }
    },
  },
  computed: {
    convertedAmount() {
      if (!this.rates[this.currency1] || !this.rates[this.currency2]) {
        return 0;
      }
      const rateFrom = this.rates[this.currency1];
      const rateTo = this.rates[this.currency2];
      return ((this.amount1 / rateFrom) * rateTo).toFixed(2);
    },
  },
};
</script>

<style>

h1 {
  text-align: center;
  margin-bottom: 20px;
}
section {
  margin-bottom: 40px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
.recipes {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}
.recipe-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  width: 300px;
}
.recipe-card h3 {
  margin: 0 0 8px;
}
.converter {
  max-width: 500px;
  margin: 0 auto;
}
.converter-row {
  display: flex;
  justify-content: space-between;
  gap: 20px;
}
.converter-section {
  display: flex;
  flex-direction: column;
  flex: 1;
}
.converter-section label {
  margin-bottom: 8px;
}
.converter-section input,
.converter-section select {
  padding: 8px;
  font-size: 16px;
  margin-bottom: 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
}
</style>
