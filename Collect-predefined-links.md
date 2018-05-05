Let's create first step which will populate queue with the specific list of links

    class SeedLinksStep : IPipelineStep
    {
        private readonly string[] links;

        public SeedLinksStep(params string[] links)
        {
            this.links = links;
        }

        /// <summary>
        /// </summary>
        /// <param name = "crawler">
        /// 	The crawler.
        /// </param>
        /// <param name = "propertyBag">
        /// 	The property bag.
        /// </param>
        public async Task ProcessAsync(ICrawler crawler, PropertyBag propertyBag)
        {
            if (propertyBag.Step.Depth == 0)
            {
                foreach(var link in this.links)
                {
                    await crawler.AddStepAsync(new Uri(link), 1);
                }
            }
        }
    }

then modify `Program.cs`


    class Program
    {
        static void Main(string[] args)
        {
            NCrawlerModule.Setup();
            Console.Out.WriteLine("Simple crawl demo");

            using (var c = new Crawler(new Uri("https://ru.wikipedia.org/wiki/The_Offspring"),
                new SeedLinksStep("https://ru.wikipedia.org/wiki/Evanescence", "https://ru.wikipedia.org/wiki/Clawfinger"),
                new DumperStep()
                )
            {
                // Custom step to visualize crawl
                MaximumThreadCount = 2,
                MaximumCrawlDepth = 10,
                ExcludeFilter = Program.ExtensionsToSkip,
            })
            {
                // Begin crawl
                c.Crawl();
            }
        }
    }

