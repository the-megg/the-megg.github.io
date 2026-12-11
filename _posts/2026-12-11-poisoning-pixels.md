# Papers That Made Me Go "Wait, What?"

On this page, I talk about published ideas in research that caught my attention.

Sometimes it's a problem that makes me go *"I didn't know this could happen??"*, where some very cool people spotted the issue, worked on it, and crushed it with an awesome solution. Sometimes it's a super clever trick for squeezing more performance out of a method everyone thought was already maxed out. And sometimes it's a beautifully written, godsend survey paper that makes me feel like *"Yeah man, it's totally normal not to know every angle of LLMs. I'm here to learn, so pleez tell me what's going on :))"*

So let's dig into 'em.

---

## Target 1: Document Screenshot Retrievers are Vulnerable to Pixel Poisoning Attacks

This one started in my IR class. I asked my prof a question that had been bugging me: *how do you deal with images in a document?* How do I index them, pull meaning out of them, and put the two streams of meaning side by side, the text on the page and the image that's supposed to complement it, so that I understand the whole topic?

His answer was brilliant in its simplicity: **take a screenshot of the page and analyze it with a vision transformer.** No separate pipelines for text and images, just treat the page as one picture. Then he gave me the paper's title and said, "check it out."

And here's where it gets fun. As I understand it so far, if you tweak the pixels of an image in just the right way, the retriever will rank it as the best match for *everything*. Searching for a vacuum cleaner? An SUV? Doesn't matter. The search engine will proudly serve you the same collection of Madagascar penguins as your top result. (Kowalski hatched this idea!!!!)

So that's the premise, and the paper is **"Document Screenshot Retrievers are Vulnerable to Pixel Poisoning Attacks."** I'll dig into it over the coming week and come back with my full report 🫡