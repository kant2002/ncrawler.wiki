Let's create first step which will create 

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