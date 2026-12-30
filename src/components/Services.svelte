<script>
  import { Scissors, Sparkles, User, Users } from "lucide-svelte";
  import Card from "./ui/card.svelte";

  const services = [
    {
      icon: Scissors,
      title: "Men's Haircut",
      description: "Quality haircuts at affordable prices",
      prices: [{ amount: "$25" }],
    },
    {
      icon: User,
      title: "Senior Men's",
      age: "62 and over",
      description: "Special pricing for seniors",
      prices: [
        { amount: "$22", note: "Mon-Fri" },
        { amount: "$25", note: "Sat-Sun" },
      ],
    },
    {
      icon: Users,
      title: "Boy's Haircut",
      age: "12 and under",
      description: "Great cuts for young men",
      prices: [
        { amount: "$22", note: "Mon-Fri" },
        { amount: "$25", note: "Sat-Sun" },
      ],
    },
    {
      icon: Scissors,
      title: "Goatee",
      description: "Trim your facial hair to perfection",
      prices: [{ amount: "$9" }],
    },
    {
      icon: Scissors,
      title: "Beard Trim",
      description: "Professional beard trimming (razor $3 extra)",
      prices: [{ amount: "$12" }],
    },
    {
      icon: Users,
      title: "Ladies and Girls",
      description: "Haircuts for women and girls",
      prices: [{ amount: "$27", note: "and up" }],
    },
    {
      icon: Sparkles,
      title: "Hot Towel Shave",
      description: "Classic barbershop hot towel shave",
      prices: [{ amount: "$25" }],
    },
    {
      icon: Scissors,
      title: "Lines, Numbers, Designs",
      description: "Add a custom detail to your cut",
      prices: [{ amount: "$3-$8", note: "extra" }],
    },
  ];
</script>

<section
  id="services"
  style="scroll-margin-top: 7em;"
  class="py-20 px-4 bg-neutral-950"
>
  <div class="max-w-7xl mx-auto">
    <div class="text-center mb-16">
      <h2 class=" uppercase tracking-wider mb-4">Haircuts and Grooming</h2>
      <p class="max-w-2xl mx-auto">Quality haircuts at affordable prices</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      {#each services as service}
        <Card
          className="bg-neutral-900 border-neutral-800 hover:border-(--color-primary) transition-all duration-300"
        >
          <!-- Header -->
          <div slot="header">
            <div
              class="w-12 h-12 rounded-full bg-amber-600/10 flex items-center justify-center mb-4"
            >
              <svelte:component
                this={service.icon}
                class="w-6 h-6 text-(--color-primary)"
              />
            </div>
            <h3 class="text-2xl font-bold leading-tight mb-2">
              {service.title}
              {#if service.age}
                <span class="text-base font-normal whitespace-nowrap"
                  >({service.age})</span
                >
              {/if}
            </h3>
            <p class="text-sm">{service.description}</p>
          </div>

          <!-- Content -->
          <div class="flex flex-wrap gap-x-8 gap-y-2">
            {#each service.prices as price}
              <p class="flex items-baseline gap-2 whitespace-nowrap">
                <strong
                  class="text-4xl font-bold leading-none text-(--color-primary)"
                  >{price.amount}</strong
                >
                {#if price.note}<span>{price.note}</span>{/if}
              </p>
            {/each}
          </div>
        </Card>
      {/each}
    </div>
  </div>
</section>
