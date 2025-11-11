<script>
  let query = "";

  const drinks = [
    { name: "Latte", type: "кава", price: 80 },
    { name: "Cappuccino", type: "кава", price: 75 },
    { name: "Americano", type: "кава", price: 60 },
    { name: "Matcha Latte", type: "чай", price: 90 },
    { name: "Black Tea", type: "чай", price: 40 },
    { name: "Green Tea", type: "чай", price: 45 },
    { name: "Lemonade", type: "напій", price: 55 },
    { name: "Cola", type: "напій", price: 50 },
  ];

  $: filtered = drinks.filter((drink) => {
    const q = query.toLowerCase();
    return (
      drink.name.toLowerCase().includes(q) ||
      drink.type.toLowerCase().includes(q)
    );
  });
</script>

<main>
  <h1>Пошук напоїв</h1>

  <input
    placeholder="Введіть назву або тип напою..."
    bind:value={query}
  />

  <p>
    Знайдено {filtered.length} з {drinks.length} напоїв
  </p>

  {#if filtered.length === 0}
    <p>Нічого не знайдено 👀</p>
  {:else}
    <ul>
      {#each filtered as drink}
        <li>
          <strong>{drink.name}</strong>
          <span> — {drink.type}, {drink.price} грн</span>
        </li>
      {/each}
    </ul>
  {/if}
</main>

<style>
  main {
    max-width: 600px;
    margin: 0 auto;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
      sans-serif;
    padding: 1.5rem;
  }

  h1 {
    text-align: center;
    margin-bottom: 1rem;
  }

  input {
    width: 100%;
    padding: 0.5rem 0.75rem;
    margin: 0.75rem 0 1rem;
    border-radius: 8px;
    border: 1px solid #ccc;
    outline: none;
    font-size: 1rem;
  }

  input:focus {
    border-color: #ff3e00;
    box-shadow: 0 0 0 1px #ff3e0033;
  }

  ul {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  li {
    padding: 0.5rem 0.25rem;
    border-bottom: 1px solid #eee;
    display: flex;
    justify-content: space-between;
    gap: 0.5rem;
  }

  li:last-child {
    border-bottom: none;
  }
</style>