# GroupWatchRecommender
Build and launch an app where a group describes what they are in the mood for and which streaming services they have, and the app recommends a movie/show everyone will enjoy watching tonight, with a short explanation of why each pick fits each person.

The goal of this project is to understand the core skills behind most LLM products today: calling a model API, getting structured output, embeddings and retrieval, ranking, and evaluation.

What makes this project different from existing technologies: 
- Group recommendations: it finds one title that works for several people with different moods, which is a harder problem than recommending for one person.
- Platform-aware: it only recommends titles available on a service someone in the group actually has.
- Measured quality: an evaluation set and published metrics show whether the retrieval and group-ranking pipeline beats simply asking an LLM. Few consumer apps publish anything like this.

