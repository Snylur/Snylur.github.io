---
title: Sunny "Number Basher" Lu
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="dark">

<script src="https://cdn.jsdelivr.net/gh/ncase/nutshell/nutshell.js"></script>
<script>
Nutshell.setOptions({
  dontEmbedHeadings: true
});
</script>

<style>
/* ---------- base: pure black, green mono, one rectangle ---------- */
:root{
  --bg:    #000;
  --ink:   #33ff33;
  --dim:   #16b016;
  --quote: #0e8f0e;
  --panel: #050d05;
  --accent:#7cff7c;
  color-scheme: dark;
}

html{ background: var(--bg); }

body{
  max-width: 80ch;
  margin: 3rem auto;
  padding: 2rem 2.5rem;
  border: 1px solid var(--ink);
  background: var(--bg);
  color: var(--ink);
  font: 16px/1.65 "IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  text-shadow: 0 0 2px rgba(51,255,51,.35);
  box-shadow: 0 0 30px rgba(51,255,51,.12);
}

@media (max-width: 700px){
  body{ margin:0; border-width:0; padding:1.25rem; }
}

/* blinking block cursor after the last line */
body::after{
  content:"\258C";
  animation: blink 1.1s steps(1) infinite;
}
@keyframes blink{ 50%{ opacity:0; } }

/* ---------- headings ---------- */
h1,h2,h3,h4{ font-weight:600; letter-spacing:.02em; }
h1{ font-size:1.35rem; }
h2{ font-size:1.15rem; }
h3{ font-size:1rem; }
h4{ font-size:1rem; color:var(--accent); }

h1::before,h2::before{
  content:"> ";
  color: var(--dim);
}

/* ---------- text ---------- */
a{
  color: var(--accent);
  text-decoration: underline;
  text-decoration-color: var(--dim);
  text-underline-offset: 3px;
}
a:hover{
  background: var(--ink);
  color: var(--bg);
  text-decoration: none;
}
strong{ color: var(--accent); }

code,pre,kbd,samp{ font-family: inherit; }
code{ background:#0a1f0a; padding:.1em .35em; }
pre{
  background: var(--panel);
  border: 1px solid var(--dim);
  padding: 1rem;
  overflow-x:auto;
}
pre code{ background:none; padding:0; }

/* quoted/indented text: darker green, never grey.
   the !important is there to beat renderers & themes that force quotes grey. */
blockquote,
.markdown-body blockquote,
.nutshell-bubble blockquote{
  margin:1.5rem 0;
  padding:.25rem 1rem;
  border-left:2px solid var(--dim);
  background:transparent;
  color: var(--quote) !important;
}
blockquote p,
blockquote li,
blockquote em,
.nutshell-bubble blockquote p{
  color: var(--quote) !important;
}

hr{ border:0; border-top:1px solid var(--dim); }

table{ border-collapse:collapse; }
th,td{ border:1px solid var(--dim); padding:.35rem .6rem; }
img{ max-width:100%; }

ul{ list-style:none; padding-left:1.5em; }
ul > li::before{
  content:"-";
  display:inline-block;
  width:1.5em;
  margin-left:-1.5em;
  color: var(--dim);
}

::selection{ background:var(--ink); color:var(--bg); }

/* ---------- nutshell: expandable links & bubbles ---------- */
.nutshell-expandable{
  border-bottom: 1px dotted var(--dim);
}
.nutshell-ball-up,
.nutshell-ball-down{
  background: var(--ink);
}

.nutshell-bubble{
  border: 1px solid var(--ink);
  border-radius: 0;
  background: var(--panel);
}
.nutshell-bubble-arrow{
  border-bottom-color: var(--ink);
  --arrow-background: var(--panel);
}
.nutshell-bubble code{ background:#0a1f0a; color:inherit; }
.nutshell-bubble blockquote{ border-left-color: var(--dim); }
.nutshell-bubble-from,
.nutshell-followup{
  color: var(--quote);
  opacity:.9;
}

/* the little black icons need inverting to show up on black */
.nutshell-heading-embed img,
.nutshell-bubble-overflow-embed-button img,
.nutshell-bubble-overflow-close img{
  filter: invert(1) sepia(1) saturate(6) hue-rotate(65deg);
}

#nutshell-close-all{
  background: var(--bg);
  color: var(--ink);
  border: 1px solid var(--ink);
  border-radius: 0;
}

.nutshell-embed-modal{ background: rgba(0,0,0,.85); }
#nutshell-embed-modal-bubble{
  background: var(--panel);
  color: var(--ink);
  border: 1px solid var(--ink);
}
</style>

## Who am I? 

If you're just here for the résumé: Click [here](https://snylur.github.io/resume.pdf). 

Hi! I'm Sunny, and my legal name is Chang Lu. Some basic stats: 

- **Age:** 18
- **Sex:** nah bro you ain't getting this forbidden information from me
- **Birthday:** November 6th
- **Year of Birth:** 2008
- **Pronouns:** she/her

I'm [:queer as fuck](#MyQueerness), probably slightly [:neurodivergent](#Neurodivergence). I have a wide range of [:interests](#MyInterests). You can find me [:online](#MyOnlinePresence) as Number Basher sometimes. I've written some [:random papers (you should probably call them explainers)](#RandomPapers), and you can also view some [:random thoughts](#RandomThoughts). 

Too many links and don't know where to start? Here's [:how others describe me](#HowOthersDescribeMe), and [:what others asked me (and my responses)](#AskMeAnything). 

Reach out to me at [luchang1106@icloud.com](mailto:luchang1106@icloud.com). 

*psst: Check out [Fork](https://snylur.github.io/fork.pdf)!* 

## :x Random Papers

Sometimes I get carried away thinking about [when polyominos can tile squares](tiling.pdf), or [when polyomino can fold into uniform-thickness rectangles](folding.pdf), or [how complex the game of HeXO is](hexo.pdf), and I write it up. 

I also [disprove of the puppet stayman bridge convention](stayman.pdf). 

## :x My Queerness

I generally don't elaborate much on my queerness, but if you want to stick some labels on me, I'm probably nonbinary, aromantic, and asexual. I tend to gravitate towards they/them pronouns but have lately been trying out she/her pronouns. I'm a furry meow! (Somehow, a golden retriever which meows way more than woofs.)

Your gender and sexuality is equally valid! 

## :x Neurodivergence

I don't really know how to think about neurodivergence. To me, it is quite obvious that I am neurodivergent or at least somewhat fundamentally different from other people. I've not been able to get a diagnosis, but if I were to describe myself, I would tag myself as having autism spectrum disorder, attention deficit (hyperactive) disorder, and some personality disorder. If I do anything stupid, please tell me! I won't be able to guess. 

## :x My Interests

I'm a general enthusiast in a lot of things! Non-exhaustive list: 

- [:Puzzles](#Puzzles)
- [:Mathematics](#Mathematics)
- [:Programming](#Programming)
- [:Rationality](#Rationality)
- [:Writing](#Writing)
- [:Linguistics](#Linguistics)

## :x Puzzles

I do a little bit of physical puzzles. (I almost collaborated with [GM 的秘密基地](https://www.youtube.com/@GM-bq6et)! Well, almost.) However, the vast majority of puzzles I do are pen-and-paper, or PDF puzzles. I helped make some puzzles for my friend Omega 3301's [Origami Puzzles](https://omega-3301.itch.io/origami-puzzles), and did playtesting for Blaž Gracar's [Herd](https://www.letibus.com/herd) and [Workworkwork](https://www.letibus.com/www) as well as the Potato Pirates co-op expansion. I've also made random puzzles in the past, some of which you can find under my [Puzzling Stack Exchange](https://puzzling.stackexchange.com/users/79896/numberbasher). 

I contribute to [PUZZDLE](https://puzzdle.net), which is a puzzle site featuring weekly puzzles. Similar, you can also find some of my puzzles on [Daily Akari](https://dailyakari.com). I also participated in puzzle hunts, and [mirrored one of my favorite puzzles](https://snylur.github.io/triddles). 

## :x Mathematics

Mathematics is my special interest! I've went a variety of mathematics contests like HMMT, SMT, DMM, BMT, and Yale math competition, so you might have met me somewhere there. Similarly, I have also attended Yau Math Camp and Ross Mathematics Program. 

I love all kinds of mathematics, but particularly combinatorics and particularly not geometry, which is funny since my research work revolves around linkages and strengthenings of Kempe's Universality Theorem. I do a lot of recreational mathematics as well, and you can frequently see me doing weird stuff in general. I'm in the PowerPoint Vexillology Discord colony (a part of Arglin's server), so you'll see me appear with Arglin Kampling and Dr. Zye particularly often. For instance, I was hanging around in the clock stream! 

You can find some mathematical content on my [YouTube channel](https://www.youtube.com/@numberbashersunny), particularly under the collaborations section. 

I work for [starmathcat](https://www.youtube.com/@starmathcat), helping write some of his worksheets! I'm also open to (online) tutoring positions — [send me an email](mailto:luchang1106@icloud.com)! 

## :x Programming

I program! Here's my [GitHub page](https://github.com/Snylur), and a [banished account](https://github.com/TvoozMagnificent). I am extremely skilled in Python, and especially in esoteric ways of programming, especially [code golfing](https://codegolf.stackexchange.com/users/111945/numberbasher) and [code obfuscation](https://pyobfusc.com/submissions2024/1843333336/). Most of my work is in Python. 

Other than that, I participated in Professor Rajiv Gandhi's [Program in Algorithmic and Combinatorial Thinking](https://algorithmicthinking.org) Year-Round and repeated as a Group II student / TA. Afterwards, Professor Rajiv Gandhi allowed me to audit University of Pennsylvania' CIS 160 and CIS 121, as well as Princeton University's COS 126. These courses allowed me to learn Java. 

I am also very familiar with $\LaTeX$, as well as Desmos. When contributing to the [HeXO Renderer open source project](https://github.com/Snylur/HeXO-Renderer), I also learned the bare minimum of Kotlin. 

## :x Rationality

I am somewhat interested in rationality. You should definitely check out [Harry Potter and the Methods of Rationality](https://www.hpmorcomic.com)! (Linked is the manga adaptation. The original text can be found [here](https://hpmor.com). I went to ESPR in 2025, if that says anything about me. 

## :x Writing

"The first words are the hardest among a writer’s journey."

Why do I write? This question presents itself to me, and I struggle to answer it. Maybe it is for relaxation. Maybe it is for reflection. Maybe it is for naught, after all. 

Yet to me, writing is an escape, a way to transport to an alternate world where you can do anything, everything — without consequences. There is one fundamental purpose to write: to imagine, to create, to explore, to be free. And sometimes, when the things in the real world come hard to bear, an alternative springs up to mind. 

Every piece of writing is a realization — the realization that there are things which could have happened that did not, that there is a plausible parallel to every plot, a tangible terrain to every turn. Every piece of writing is a beginning, the start of something revolutionary. 

Every piece of writing is a realization — the realization of that alternative world, putting every thought and every imagination into literal literary existence, transforming every creation to concrete words. Every piece of writing is a conclusion, the end of something revolutionary. 

So we write. We dance beneath the shining light, mastering our every might, and write.

This sounds interesting? This is an abandoned project, but you can read whatever has been completed [here](https://numbas.notion.site/kerut-nevodaq). 

## :x Linguistics

*toki a! mi ken toki pona lili. sina o toki tawa mi kepeken toki pona, la mi ken pona e toki pona mi a!* 

I honestly don't know much about linguistics, but I am a general enthusiast in the interesting puzzles it provides. I want to make a conlang at some point, but I don't know where to start. 

## :x My Online Presence

You can pretty much find me as Number Basher online pretty consistently! My discord is `sunny_lu_89`, and my E-mail is `luchang1106@icloud.com`. 

You can find me as [Sunny "Number Basher" Lu](https://www.youtube.com/@numberbashersunny) on YouTube, where I make a weird assortment of content which you may find interesting if you're a nerd. If you're into mathematics, particularly check out my collaborations with [3cycle](https://www.youtube.com/@3cycle). I also moderate [Dr. Zye's channel](https://www.youtube.com/@DrZye) and commentated along his 60-hour stream series. 

## :x How Others Describe Me

In March of 2026, I gave a survey to around 30 people asking: 

> hi! random question, if you don't mind — what are one to three things about me which you think are most interesting?

In September, I redid the survey and got slightly different results. 

You can view the [:March 2026 results](#March2026Poll) and [:September 2026 results](#September2026Poll). 

## :x March 2026 Poll

On WeChat, which is representative of my IRL friend group, I received the following responses (with multiplicity): 

- You like mathematics
- You speak toki pona
- You have an intriguing lunch preference
- You are a human
- You like starting random, thoughtful topics
- You are sometimes humorous
- You play tetris
- You are a human
- You have a strong intuition for problems and puzzles
- You are talkative
- You are active in weird discord groups
- You are able to learn things efficiency
- You seem good at and knowledgeable about mathematics
- You seem genuinely self-content instead of performative
- You think a lot and have your priorities straight
- You went to a television program called Super Brain
- You do random stuff in classes and get away with it
- You are comfortable asking random stuff like this question
- You are really into the things which you stufy
- You have diverse interests
- You want to go to MIT
- You are a mysterious person to me
- You become very focused when doing math
- You don't defend yourself when you are misunderstood
- You like to sing and be creative with it
- You know a lot of obscure mathematics
- You have a unique way of analyzing things
- You say "great chapter" to me every time
- You do a lot of puzzle hunts
- You went to a television program called Super Brain
- You think about exotic math problems
- You are very active in literature class
- You know a lot of random games
- You are in a variety of discord servers
- You type very fast
- You sing
- You play
- You learn
- You play chess
- You do mathematics
- You care about my emotions if and only if I explicitly express this
- You are interested in origami puzzles
- You are a friendly autistic furry nerd mathematician
- You are very easily understandable through your moments posts
- You participate in PowerPoint Vexillology

On Discord: 

- You name "Sunny" is interesting
- You participated in a hexagonal tic tac toe tournament
- You talk in a kind of autistic way
- You make some weird jokes
- You express a very abstract nonbinary gender
- You have formatting quirks in your messages
- You sometimes incorporate toki pona in your messages
- You like origami puzzles
- You seem to be involved in game-like math communities
- You make (good) fun of me a lot
- You use intentionally unconventional language
- You seem very enthusiastic about the concept of headspace

## :x September 2026 Poll

On WeChat: 

- You consistently wear a yellow jacket featuring Harry Potter
- You are talented in investigation and mathematics
- You are very humorous
- You are very willing to be helpful
- You seem highly immersed in your thoughts
- You do mathematics
- You are academically strong
- You are good at mathematics
- You discovered a game-breaking meta in Fork Five
- You do a lot of mathematics
- You have a fountain of energy and confidence that never seems to drain, even on low days
- You seem to present your authentic self everywhere
- Your interpretation of life is intriguing and poetic
- You can jump into stuff like puzzles, games, quizzes, etc. without practicing
- You have a sense of innocence
- You have a brilliant mind
- You have curiosity
- You have a passion for mathematics
- You want to understand yourself
- you have intelligence beyond imagination

## :x Ask Me Anything

In September of 2026, I polled this: 

> if i were to genuinely answer one question to the best of my ability, what would you ask me? (if i can, i will answer!)

On WeChat, I got the following responses: 

- What do you think of SSBS (my high school)?
- *I don't really think its curriculum has helped me immensely, since I self-study better than getting passive taught in school. However, the teachers are really supportive and helpful if you reach out to them, which is really much better than any other school I know. It's also simply the Schelling point of talented, academically strong, and interesting people.* 
- How do you plan on making money after you enter college?
- *Great question! I sometimes get especially depressed thinking about this, but lately I've been finding opportunities to earn money simply by making educational material. I did tutoring for a friend and also now make worksheets and earn money. Even though it's definitely not sustainable right now, I can definitely scale this if I absolutely have to. Of course, my plan A is becoming a professor.* 
- Did you choose to become "Sunny"? 
- *Honestly, I don't know if I have much of a choice anyhow. I definitely think I am completely capable of being somebody else in a highly similar alternative universe (which is my way of thinking about these questions), so I guess maybe. But if I were to be given a million chances, I'd take Sunny a million times. It's just part of me that's not really changeable, so I guess there was no choice after all.* 
- What is your take on the "what is the meaning of the universe" question? 
- *Honestly, I don't know. I like the notion that there is fundamentally no meaning, so nihilism, and I also like hedonism. It's simply not a thing worth thinking about for me right now as it just makes me depressed, but my throw-off answer is that living, for an individual, is to maximum some notion of happiness that is hard to define. As for the universe, any meaning is purely interpretive and emergent, so to me, the meaning of the universe is to make me happy.* 
- How to prove Goldbach's conjecture? 
- *I don't know. (See, this is why I add the "best of my ability" clause.)* 
- What do you think makes you different from the majority of people, and how do you feel being yourself? 
- *There definitely a fundamentally disordered part of me that seeks attention, but honestly I feel like it has been a great motivator for me than anything so I'm unwilling to let it go. Being myself is really fine for me since it allows me to put the limited energy I have to the things which I truly want to do, even if it means I get misunderstood (though typically only by people I don't care about).* 
- What would be the most impressive (to you) thing you could plausibly achieve in your life and will you try to achieve it? 
- *I honestly cannot conceive of the most impressive thing I can plausibly do (let's say become a version of Mr. Beast), but if I were to limit the scope to the next year, then it would be to get into MIT. Ultimately, though, I think I don't have to try to aim for a really impressive thing in the long run and I should just focus on doing the small things that lead to better results on average.* 
- When will you find the next game-breaking Fork Five meta? 
- *I don't know if it's possible. I think there's definitely more work that can be done to optimize the snek formation, so I would start from there. I don't forsee myself trying to break the game soon though.* 
- Among the things you are interested in, is there a connection between them? For instance, mathematics and furries. 
- *An interest in mathematics and furries correlates very significantly with neurodivergence and nerdiness. In general, you have to be built different to like mathematics, and also built different to like furries.* 
- At which age did you start liking mathematics? 
- *When I was really small. Like, six or seven years old when I discovered that $(x+1)^2=x^2+x+(x+1)$.* 
- Why do you choose to study math? 
- *I think it's a combination of my parents who sowed a seed of interest in me really early and the positive feedback loop where my interest in mathematics makes me do more mathematics, be better and more knowledgeable about it, and hence be even more interested in it. It's just been part of my life ever since I was super young.* 
- What is your view on the existance of the trans community (especially mtf)? 
- *I don't think there's much to it, honestly. I'm not familiar with any trans-exclusive communities (though I guess the fact that I am nonbinary makes me "trans" by its definition), so I can't say about that. I am active in a lot of communities which happen to be trans-heavy (like a lot of math servers), and in general these communities are more wholesome than average. I'm aware and not surprised by the existence of trans communities and specifically mtf trans communities as well, especially since a lot of stuff can be specific (GAHT, mtf voice training) to these communities.* 
- If you had a choice, how would you present yourself? 
- *Exactly how I present myself right now! I don't really like the way the universe is shape what I am, at least not in any restricting way. I might envision a universe where I'm a therian, I guess.* 
- Can we find a Turing halting machine that determines whether a program will halt in finite time?
- *No. Otherwise, I can build a turing machine that decides if itself halts, and halts iff it doesn't halt.* 
- What is a belief of yours that you think is quite different from most of your peers?
- *I believe that everyone is intrinsically selfish, and also that that is completely fine and valid.* 
- Do you think you have free will? 
- *I don't know...? I don't completely know how to define free will in a way that doesn't simply trivialize the problem. By process of elimination, however, I would rather believe that we do have free will.* 
- Were you always aromantic asexual? Did you ever have a crush? 
- *I think I was always asexual; I'm less sure about aromantic. I wouldn't say I've ever had a crush. My queerness has led to me being close friends with both boys and girls, but I think there is a meaningful difference between this kind of friendship and any kind of romantic (or for that matter, sexual) desire. I don't think I ever will get a significant other, and I simply can't imagine myself having sex. Of course, I do very much believe in platonic relationships.* 
- Does it feel tiring presenting yourself as "Sunny Chang 'Number Basher' Lu" everywhere in your life? 
- *Yah, kind of. I never felt like I was ever even capable of shaping who I am for different people; I can try to put on a specific state of mind (or, as some may call, emotion), but I cannot fundamentally change or alter the appearance of my personality, or effectively put on a mask. I think it's possible that the current Sunny is some form of mask, but I don't know and it's definitely not something I consciously do. I never found it tiring, but there were some cases where I wish I could just be someone else / put on a different face.* 
- How did you develop such a strong intuition for things such as mathematics? 
- *Exposure and engagement. Exposure is the part where I watch YouTube videos, listen to online courses, and see interesting ideas unfold in front of me. These teach me fundamental ways of thinking about things. This is especially easy for me because I am simply fascinated by all of these mathematical objects, and so I want to learn more. For instance, when I was in around seventh or eighth grade, I read "The Curious Incident of the Dog in the Night-Time" for the first time, and instead of analyzing the characters and the plot like a normal human being, I decided to hyperfixate on the specific game of Conway's Soldiers, under which lies the fundamental concept of invariants that applies to a lot of math problems. But exposure is not enough; you also need engagement, which is where you actually go ahead and solve problems. These can be contest problems, but those in general only make you better at contests, and weakly correlates with true mathematical skill. I typically focus on mathematical puzzles, random questions I find online that I just attempt to solve, and the occasional question I just ponder or a friend just raises up to me. Honestly, this exposure-engagement guideline applies quite universally. I learned programming because I was exposed really young to what it can do, then did extensive programming in Scratch and Python. Honestly, the root of both exposure and engagement for me is curiosity, but that's probably not the only way.* 
- Do you think mathematics is something we discover or something we create? And has your experience with mathematics changed your answer?
- *That's an interesting question! I don't think there's a binary here — I think mathematics is about creating certain objects, patterns, or restrictions, and then discovering their properties. So in that way, mathematics is a combination of creation and discovery. I haven't thought about this question deeply before, but I guess a long, long time ago I would've thought of mathematics as simply solving problems — neither creation nor discovery.* 

On Discord: 

- Whats the capital of Paraguay?
- *I don't know but a Google Search claims its Asunción and I believe it.* 
- Define the concept of infinity. 
- What is Joe Biden's favorite ice cream flavor?
- *I don't know. (See, this is why I add the "best of my ability" clause.)* 
- How was your experience collaborating with Dr. Zye?
- *Dr. Zye was wonderful to work with! He's way too accepting of my ideas to be honest, and it was genuinely wonderful being together with him in general, from the clock streams to the 3cycle videos. I'd do it again, 10/10.* 
- What’s the meaning of life?
- *To copy from another answer, honestly, I don't know. I like the notion that there is fundamentally no meaning, so nihilism, and I also like hedonism. It's simply not a thing worth thinking about for me right now as it just makes me depressed, but my throw-off answer is that living, for an individual, is to maximum some notion of happiness that is hard to define.* 
- What's your opinion on the word "the"?
- *Absolutely overrated, goes into D tier. I'm used to it but if one were to reconstruct English, it's definitely a word to go. Unless you want to do cryptographic analysis, in which case, S tier.* 
- Favorite card in a deck of cards? 
- *Seven of spades.* 
- If you could become perfect on a skill you have never tried, which one would it be?
- *Honestly, I can't think of many skills I have not tried, so it might just be fursuit-making. I have many skills I've tried but absolutely failed at, like drawing, so I'm definitely picking that if that is available.* 
- Would you be my friend? 
- *Yes.* 
- If you were to be immortalized as an object because of your STEM work (think euler, volt, ohm, watt, lagrangian, etc etc etc), what would you like to be and in what domain? 
- *I will exploit the fact that I will be immortalized to choose a particularly niche domain. PowerPoint vexillology and HeXO are on my list, but it would honestly likely be my work on linkages. That way, because I'm immortalized, my very niche domain will suddenly become famous. I would call it the "numberbasherian" linkage setup.* 
- What is Chaitin's constant for Chaitin's machine in his work *The Limits of Mathematics*? 
- *I don't know. (See, this is why I add the "best of my ability" clause.)* 
- Would you be able to solve a millennium problem? 
- *I'm surprisingly not very familiar with millennium problems as they don't connect to my fields of interest. In terms of what I deal with, the P versus NP problem is probably closest, but I don't think I will come close to resolving it. It also simply doesn't matter to me, so I probably won't concentrate on it.* 
- What do you think the role of mathematics (and study in general) will be if/when LLMs are sufficiently powerful to automate them? 
- *I simply don't believe anything short of general intelligence can automate the creative process of determining mathematical problems and solving them. A lot of information is already readily available on the internet, it just takes the right mindset to search them up. If we do have general intelligence, we have bigger things to worry about. I would prioritize not having general intelligence eradicate or effectively destroy the entire human race.* 
- How would you define the concept of infinity? 
- *Infinity is an object for which adjoining it into the ring of integers gives a partially ordered set where every integer is less than infinity. Of course, this is the ordinal notion of infinity, and the cardinal notion of infinity would have to involve cardinal set theory, which is a cardinal sin.* 
- Will you go back to Super Brain? 
- *Not in the forseeable future. I might return it after I graduate or something, or as a guest if they want me to.* 
- What's a question you wish more people asked you?
- *I would want more genuinely philosophical questions, and such meta answers are also really well-received. For instance, some people asked me what the meaning of life is, or what I think about the impact of LLMs on the role mathematics plays in education.*

If you've read all the way till here, either you just scrolled to the bottom or you're really interested in me! If it's the latter, thank you! If you have any questions, feel free to ask through my Discord or E-mail! 

## :x 20261204

```
upon my untimely arrival at the pearly gates
slightly before my admission
the angel had rolled up my sleeves
saw the blemish, asked of it, and i answered

beneath the cut there was blood
and the scar that had covered it has not left
where the red had bled so uncontrollably
into the papers so white

and while regions of the cicatrization had faded
the pain had not
the slightly tinted patch of skin an eternal reminder
of the metal rod which had slid

i used to play the piano
danced amongst the eighty-eight keys of black and white
but now my hands grow old, tired, and retired
and the classics became things i never retried

it was out of my control
sometimes they trembled, or just felt limp
didn't know why but the somatization persisted
wished it to stop but then these were wishes

oh there were wishes
```

## :x 20261202

```
it was about the fragments of our memories
joined together, end to end
yet in an order which seemed alien and disoriented

why must our emotions terminate at unknowns
lingering questions left unanswered
when strangers become friends, and friends become strangers yet again

day and day, night and night, one after another
when will it ever stop
when can i start living, living, living again? 

what did it mean
my dream
what was it

it was a cat in the form of an angel
lifting the weight of a dozen skies
with a ladder

the cascading thoughts run like water
down a stream of twists and turns
down
down
down
down they flow
and splash into a puddle that seems so irregular

what was i about to say
the things come to mind but the words and phrases that express them, 
don't

they scatter
like the waves unrelentingly splashing against the shore

so

is it all done
is it all done for

is it all good
is it all good then

is it all ended
ended
```

## :x 20261201

```
when they dance
they lead me to a trance
trapped without a stance
in this falsy romance

but what if
by chance
it was suddenly broken
by an interesting instance
of questionable substance
would you fancy that

I speak but devoid of words
into this unknown void of words
into this plastic metalloid
I toyed with language
yet avoided words
voided words of their meaning
is there meaning
in their meaning
that they're meaning

do you see?
do you see
the essence in the presence of absence?
they form questions of acceptance
and shadows of malevolence
as though they were in some ambivalent equivalence

how can the letters be enough?
alphabets but carry deformed existence, 
for gathering hypocrisies it just killed
like my nocturnal overbearings, plagued questionably, 
rightfully sworn, torn upside-down, 
vehemently waning, excruciatingly yelling. 
zero. 
that's the purpose it serves, 
at the end of the line.
```

## :x 20261113

```
The fluttering of the butterflies                                                              The stuttering of my voice
How I precompute my every move                         and                         Rethink every choice                         after it's been made
                                                                                                                                                                                          (after it's been made)    x2
The juggling of two separate lives                                                          The struggling to cope
How I wished that I could dream                        just to                        Regain some lost hope
To dream of the vast scenery                                                     To dream of hidden lands
             To dream of all the memories                                                     that slipped right through my hands

I'd stop            and see            the fantasies beyond                             The fa—            —ded visions            awkwardly prolonged
I'd wait            right there       staring at myself                                     Forgetting the roads I've walked
                                                                                                                         (Forgetting how far I've come)                                (how far I've come)

I don't need no motivation            living my own life            I know what I want to do and I just have to do it
I don't need no confirmation            living my own life            I know what I want to do and there's nothing more to it
I don't need no invitation            living my own life            I know what I want to do and I just have to do it
I don't need no d'liberation            living my own life            I know what I want to do and there's nothing more to it

// format may be screwed over, sorry!
```

## :x 20261106

main.py

```python3
from helper import World

print("Hello, World! ")
world = World("Earth")
world.register_user("Sunny Lu", age=17)
sunny = world.get_users_by_name("Sunny Lu")[0]
sunny.set_age(18)
age = sunny.get_age()
assert age == 18, "Implementation failed to set age to 18. "

from rich import print # you may have to install `rich`
from time import sleep
def roll_credits(credits, pause=0.5, extra_pause=1.5) -> bool: 
  """
  Display `credits` line by line, with `pause` seconds
  of pause between each line, and `extra_pause` seconds
  of pause at section break (a line containing only `=`
  characters). Returns boolean status. 
  """
  try: 
    for line in credits.split('\n'): 
      print(line)
      sleep(extra_pause if line == '=' * len(line) else pause)
  except BaseException as e: 
    print("[red]Error raised in [purple]roll_credits[/]. [/]")
    return False
  else: 
    return True

roll_credits(fr"""

I don't normally write stuff for my birthday. 

Last year, I was about to write one, 
but I didn't really know what to write about. 

But there's something specific about my
{age}th birthday that makes it something monumental. 
{age} is a nice number. It's a Christmas tree number, 
because {2 * 3**2 = }. Every prime which is equivalent
to 3 mod 4 occurs an even number of times, so by
Fermat's Christmas Theorem, it can be written as the
sum of two squares, namely {3**2 + 3**2 = }. 

I'm not really sure why {age} is of such importance, 
but sure enough it does. And this year, it hit different. 
There's something distinct about the time period
from 2025 nov to 2026 nov that is just so surreal. 

==========================================================

| Gratitude

If there's one thing I've learned, it's gratitude. 
This year, I interacted with a lot of people online, 
and it taught me just how privileged I am, 
to be able to have a good economic living condition
(even if its not rich enough to afford fursuits)
and also to be able to have parents, friends, and
classmates who support me through the things I like doing. 

I'm a very psychologically and mentally, uhhhh, 
"interesting" person, so I can be hard to deal with. 
I appreciate all the support y'all have given me, 
especially my IRL friends! (You know who you are meow :3) 

Thank you for being here! If you're reading this, 
this much down into a birthday rant, that means you care
about me, and I appreciate that. 

I'm grateful for the things I have, 
for the world I can live in, 
for the achievements I had, 
for the contexts in which I stand, 
and for the endless gratitudes that others have extended
towards me. 

==========================================================

| Community

Through my interaction with people online, I have
continuously involved myself in all sorts of communities, 
especially those which are more mathematically or
technically focused. 

Each and every one of these communities has deeply shaped
who I am, but I wish to vaguely allude to some of them
which were incredibly impactful. If you are genuinely
interested in these communities, they are relatively easy
to find with a straightforward search. 

For the sake of privacy, I won't explicitly link any server
or name any particular person. 

| PowerPoint

It has almost been a year, but I still remember every bit
of it. The video, seeing it, contemplating strategies, 
being highly active in a Discord server... 
it all started here. The madness, staring at SmartArt
for hours on end until we made that critical observation, 
and reading Ramanujan papers and Grundlagen der Geometrie...
it all led to this. 

So many friends I met along the way, so many figures
I have never dreamed of meeting. Specific thanks to
the server owner! Helped me with some stuff pertaining to
my mathematical research. That was insane. Side effect: 
I became a furry. 

Easily most life-changing thing I've ever done, leading into
so many hours of livestreams, additional content, 
and then into Math Club, with me presenting my ideas
through seminars. (As a side quest, a video with me as
a collaborator got 1M views!) 

I can't wait for part 3. 

| HeXO

March. A video. Pieces on a hexagonal grid. 
Hundreds of hours placing said pieces to get #1 rank. 

Another wild experience for me, interacting with so much people
to perfect a game, defining terminology, contributing to
the open source bot (and learning a programming language for it), 
refining strategies, proving mathematical results, giving talks, 
participating and commentating on tournaments, participating
in events, moderating the community, building the community, 
and getting content creators to play it... It feels so surreal. 

(As a side quest, learned Omok and placed #1 in an Omok tourney
for HeXO players.) 

| starmathcat

starmathcat was something more recent, around August this year. 
Most notably, it has really helped with my productivity in ways
which I do not fully comprehend, but I also made
a lot of friends, which was really nice. Also met a lot of
old (furry) friends. starmathcat showed me a possible future
for me, where I can produce content, be happy, whilst earning
a living. I ended up making worksheets for him, and became
(trial) moderator. 

I want to do more such content, and I believe I will! 

==========================================================

| Piano

I've started liking piano-playing more, ever since Ross
(which was also nice meow) and taking Music Theory. 
Piano is especially soothing for it, especially as I
endured stressful times of college applications, et cetera. 

| Research

I've made steady progress on a research project I'm actually
proud of! No details though. 

==========================================================

| Identity

It's truly an experience to turn {age}. Conventionally, 
it is a symbol for coming of age and maturity, 
signifying adulthood. But I've mostly been more confused. 
Something about me is different. 

I've always known (well, suspected strongly enough
to accept it as an axiom in my system) that I am
neurodivergent. A bit more than a year ago, I was first
introduced to furries, and now I've seen so much more, 
as well as my previous friends turning into (or simply
being more open about them being) furries / therians, 
and something about it gradually resonated more and more. 
It just felt like a more free way to express myself, 
and I take it with no regrets. 

There, I said it. I'm a furry. Meow! 

But there's other stuff that compelled me to further explore
my identity. I couldn't understand (except from a 
surface-level, definition-oriented view) love, 
particularly the kind which is sexual in essence, 
but also romantic love. Even as I tried to relate to my
previous experiences, it felt more as if I was out-of-place
playing the role of someone expressing love, if anything. 
Hence, provisionally, I consider myself aromantic asexual. 
I've definitely brought this up multiple times in a joking
manner, like

> [name]: So consider your boyfriend or girlfriend...
> me: F*ck you, [name], I'm aroace

Around the time, I was already pretty certain I was aroace. 

There's other stuff, but that... I'll leave to another time. 

==========================================================

| End

To live, is a unique act of partaking in a fragment of
what is known as the "human experience". 

Nobody knows what it truly means. 

""")

exit(0)
```

helper.py

```python3
class User: 
  def __init__(self, name, age=0): 
    self.__name, self.__age = name, age
  def set_age(self, age=None): 
    old = self.__age
    if age is None: age = old + 1
    self.__age = age
    return old
  def get_name(self): return self.__name
  def get_age(self): return self.__age

class World:
  def __init__(self, name, users=None):
    if users is None: users = []
    self.__name, self.__users = name, users
  def register_user(self, *args, **kwargs): 
    self.__users.append(User(*args, **kwargs))
  def get_users_by_name(self, name): 
    return [
      user for user in self.__users
      if user.get_name() == name
    ]
```

## :x 20261101

Something elegant about writing is that it is a timeless statue of one's thoughts that transgresses time. — Sunny Lu

Here is a collection of things I have written about Tetris: 

As an example, a hypothetical Tetris AI might optimize for how fast it scores — or its score over its playtime — whereas an AGI might optimize for something vastly more complex, like, as some AI researchers claim, the coherent extrapolated volition — a conceptual abstraction of the predicted preferences not of an existing individual or collective but of a hypothetical more knowledgeable and rational human being. — Sunny Lu, "Chillingworth: A Mirror into AI Research", written in Autumn of 2025

Life is like Tetris, in a sense. It’s an optimization problem, yet it is also which gets increasingly more tense, spiraling increasingly out of control. There is no fundamental control, only pieces falling faster and faster, as you struggle to strangle them into place. You keep clearing lines, you keep doing things, but more blocks pile up over time and it seems to never end. — Sunny Lu, "Kerut-nevödaq", written in Summer of 2026

When not exploring something mathematics-related (which is great fun to me as well), I often turn to Tetris for the satisfaction in perfectly navigating the randomly generated pieces into planned setups and clean line-clears, like navigating the unpredictable vicissitudes in life. — Sunny Lu, untitled, written in Autumn of 2026

## :x 20261022

```
i watch you tear apart
my prose
my lines
my words
to "better it"
but i regretted it

you said you'd edit it
you vetted it
setted it
letted it
said it bettered it
but it bothered me

i watch you tear apart
my soul
my dream
my life
to "better it"
and i'd forgotten it

you said you'd solder it
you soldiered it
bouldered it
shouldered it
said it wonder ed-it
but it murdered me

i watch you tear apart
the signs
the lies
the world
to "better it"
and i don't care for it

you said you'd root for me
you held for me
sold for me
killed for me
said it tempered it
but it tethered me

i watch you tear apart
your traps
your time
your self
to "better it"
and i just let it be...
```

## :x 20261003

```
bro ken words
bro ken dreams
bro ken phra ses
in this bro ken world

when e very thing turns in to
frag ments it all be comes
things so en tan gled
things so en ter twined

when no thing can compare to
my own de si res
it feels so tra gic
yet so ma gic

i want to sing it out
e very slim mer of my hope
e very tor ture i've been through

i want to sketch it out
e very mo ment of my doubt
e very line of rea son i saw and sought to tear out

e very me mo ry
e very stra te gy
e very line
e very day
e very mo ra
e very pain
e very word
e very time
e very thing that i'd re morse
e very des ti na tion
e very des ti ny

when it feels
like parts
put to ge ther with out rea son
does it feel
like some thing's out of place

e ven if it feels so wrong
e ven if it feels so right
i
cry

in the days
in the world
of the things that we were told
the things i said come back to me a gain

and i see
and i hear
all the things that then were there
the things i felt come back to me a gain

e very chant
e very grain
e very thought that's led as tray
e very con de scen ding shou ting an gry voice
e very turn
e very road
e very thing has been fore told
yet i stay
i stay
for e very, e very thing
```

## :x 20260912

```
i
look up on the people who have the courage to finish it all
because i still want to live
live all the amazing things in life
if only i wanted to die
but i don't
so it's not so simple
```

## :x 20260906

welcome to episode five of my puddles of thought

tw: death

(i'm fine, i just have... bad thinking patterns)

writing. its about words on a paper. letters. things coming into conversation, talking, vocal cords. singing, maybe. music. beethoven. that piano at ross. paper cranes. paper. again. arglin. bridges. linkages. straight lines, lining up, waiting, the essence of time. something about a ripple, crippling, financial strategy and business decisions. something about artificial intelligence and trees, paper. again. repeat. desmos. function. monadic. monad. isolated. death. quick. run. fascinating. glory. gold. autism. something about something i don't really know how to express, but it's there. running through thought. firing. fox. inkblob. something which is too fast to document. youtube. career. flags. my entire life. what is all of it for? but no time. quick. light. fast. lighter. burns. chemistry. love. lack. absense. childhood. astonishment. detonation. bombs. camp. english. mathematics. subjects. objects. toki pona. language of the lost, kasane teto. hatsune miku. death. suicide. forty lives every minute. deaths. deaths. river. blood. red. blue. purple. minecraft. switch. flip flop. adder. something that does mathematics. calculator. that's me. that would be me. some sort of coherence forming. sentences. childhood, in the sense of psychology. seeing typos form and correcting them. es, s, living, not living, something about the arbitrary nature of consciousness itself. systems. nicky case, loopy systems. where i've gone. this very post. parents. death. cycle. death. something. death. something something something something something. i want to live. there's something left for me to do. i want to do that. something. something something but i don't know what. death. spiral. despair. quick. lift. life. conway. game. mathematics. linkages. throw everything. tomatoes. fun. bullshit. integration. fragments. utilities. a joke. something. i forgot, what was i supposed to remember again. death. death. death. something gloomy. rainy. sunny. shade. area. perimeter. triangle. whatever it takes. square. hazbin hotel and hell. what the fuck am i going to write. fuck. fuck. death. fuck. fuck. fuck. fuck. mathematics. fuck. fuck. time. no time left. something is running out and i have to go. something to do. fuck. fuck. death. fuck. fuck. death. the game. i have lost the game. think about the game. stop thinking about the game. think about the game. i have lost the game. good. continue thinking about that. system repairing, going into emergency repair. death. fuck. the game. think about the game. think about the game for fuck's sake. the game. crazy. i was crazy once. they trapped me somewhere, i forgot. something. copypasta, it's funny yes. fuck. something. death. getting out of here. doors. locks. keys. numbers. strategies. 

holy shit i'm not doing that again...

## :x Random Thoughts
2026: [:December 4th](#20261204), [:December 2nd](#20261202), [:December 1st](#20261201), [:November 13th](#20261113), [:November 6th](#20261106), [:November 1st](#20261101), [:October 22nd](#20261022), [:October 3rd](#20261003), [:September 12th](#20260912), [:September 6th](#20260906) (tw: death)
