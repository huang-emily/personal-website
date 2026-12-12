<script lang="ts">
    const tools = [
        {
            category: "Data Analytics",
            list: [
                {
                    tool_name: "SQL",
                    icon: "/sql.svg",
                }, 
                {
                    tool_name: "BigQuery",
                    icon: "/bigquery.svg",
                }, 
                {
                    tool_name:"Python",
                    icon: "/python.svg",
                },
                {
                    tool_name: "Tableau", 
                    icon: "/tableau.svg",
                },
                {
                    tool_name: "Excel",
                    icon: "/excel.svg",
                },
                {
                    tool_name: "Claude",
                    icon: "/claude.svg",
                },
                {
                    tool_name: "Gemini",
                    icon: "/google-gemini.svg",
                }
            ]
        },
        {
            category: "Web Development",
            list: [
                {
                    tool_name:"HTML",
                    icon: "/html.svg",
                },
                {
                    tool_name:"CSS",
                    icon: "/css.svg",
                },
                {
                    tool_name: "Tailwind", 
                    icon: "/tailwind.svg",
                },
                {
                    tool_name: "JavaScript", 
                    icon: "/javascript.svg",
                },
                {
                    tool_name: "Svelte",
                    icon: "/svelte.svg",
                },
                {
                    tool_name: "Flask",
                    icon: "/flask.svg",
                    invertDark: true,
                }, 
            ]
        }
    ]
    
    const skills = [
        { 
            before: "Adapting quickly to ", 
            key: "unfamiliar domains ", 
            after: "and tools" },
        { 
            before: "Translating ", 
            key: "data findings", 
            after: " for any audience" },
        { 
            before: "Uncovering the ", 
            key: "real question", 
            after: " behind any request" },
        { 
            before: "Finding ", 
            key: "creative angles", 
            after: " in messy data" },
    ];

    $effect(() => {
        const encEmail = "ZWh1YW4wMTVAZ21haWwuY29t";
        const email = document.getElementById("contact");
        email?.setAttribute("href", "mailto:".concat(atob(encEmail)));
    })
</script>

<section id="tools" class="mt-4 p-2">
    <!-- TEXT AFTER HEADER -->
    <div class="max-w-2xl flex flex-col gap-y-4">
        <h1 class="-mb-3 text-center text-2xl md:text-3xl font-semibold underline decoration-wavy decoration-3 decoration-sky-500">Toolkit</h1>

        <!-- Tools -->
        <div class="flex flex-col gap-y-2 justify-center">
            {#each tools as tool}
                <div class="mt-2 border-2 border-dashed rounded-2xl p-2 pr-4 md:p-6">
                    <h1 class="text-center text-lg md:text-xl lg:text-2xl font-medium mb-2">{tool.category}</h1>

                    <div class="font-light my-3 flex flex-wrap justify-center gap-x-4 gap-y-4">
                        {#each tool.list as item}
                            <div class="flex flex-row justify-center items-center gap-x-1 grow
                                        basis-[calc(50%-0.5rem)] md:basis-[calc((100%-2rem)/3)]">
                                <img class="w-8 {item.invertDark ? 'dark:invert' : ''}" src={item.icon} alt="{item.tool_name} icon" />
                                <h2 class="w-min text-sm sm:text-base md:text-lg lg:text-xl">{item.tool_name}</h2>
                            </div>
                        {/each}
                    </div>
                </div>
            {/each}
        </div>

        <!-- Strengths -->
        <div class="mt-3 flex flex-col">
            <h1 class="mb-1 md:mb-2 text-center text-2xl md:text-3xl font-semibold underline decoration-wavy decoration-3 decoration-sky-500">Strengths</h1>

            <!-- display skills -->
            <div class="mx-auto pl-6 grid grid-cols-1 gap-y-2">
                <ul class="list-none flex flex-col gap-y-2 text-md sm:text-lg md:text-xl">
                {#each skills as s}
                    <li class="flex gap-x-2 font-light">
                        <span class="text-sky-500" aria-hidden="true">✦</span>
                        <span>{s.before}<span class="">{s.key}</span>{s.after}</span>
                    </li>
                {/each}
                </ul>
            </div>
        </div>
            
    </div>
</section>

<style lang="postcss">
    @reference "tailwindcss";
</style>