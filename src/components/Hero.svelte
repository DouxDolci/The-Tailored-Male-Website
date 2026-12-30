<script>
  import logo from "$assets/logo.png?url";
  import heroBg from "$assets/hero-bg.webp?url";
</script>

<section
  id="home"
  style="background-image: url({heroBg}); background-size: cover; background-position: center; height: min(100vh, 900px);"
  class="relative flex items-center justify-center text-center"
>
  <div class="absolute inset-0 bg-black opacity-50"></div>
  <div class="relative z-10 flex flex-col items-center px-4 gap-4 mt-[100px]">
    <img alt="The project logo" src={logo} class="h-48 w-48" />
    <h1>
      Great Haircuts <span><br />in East Setauket</span>
    </h1>
    <p class="text-lg md:text-xl">Serving the community for years</p>
    <div class="mt-8 flex gap-4 place-items-center">
      <a href="#services" class="button-primary mr-4" role="button">
        Our Services
      </a>
      <a href="#contact" class="button-secondary" role="button"> Visit Us </a>
    </div>
  </div>
</section>
