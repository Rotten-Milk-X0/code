<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Slow-Burn Hearts</title>
  <style>
    body {
      background: #050510;
      color: #f5f5ff;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      min-height: 100vh;
    }
    #game {
      max-width: 900px;
      padding: 20px 24px 40px;
      margin: 30px 10px;
      background: rgba(10,10,20,0.95);
      border-radius: 12px;
      box-shadow: 0 0 20px rgba(0,0,0,0.6);
      position: relative;
      overflow: hidden;
    }
    h1 {
      text-align: center;
      margin-top: 0;
      color: #ff9ad5;
      letter-spacing: 1px;
    }
    #chapter {
      text-align: center;
      font-size: 14px;
      color: #b3b3ff;
      margin-bottom: 8px;
    }
    #image {
      width: 100%;
      height: 180px;
      border-radius: 10px;
      background-size: cover;
      background-position: center;
      margin-bottom: 16px;
      border: 1px solid #33334a;
    }
    #text {
      white-space: pre-wrap;
      line-height: 1.6;
      margin-bottom: 20px;
      min-height: 180px;
    }
    #choices {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    button.choice {
      background: #26263a;
      color: #f5f5ff;
      border: 1px solid #444466;
      border-radius: 8px;
      padding: 10px 14px;
      text-align: left;
      cursor: pointer;
      font-size: 15px;
      transition: background 0.15s, transform 0.05s;
    }
    button.choice:hover {
      background: #343457;
    }
    button.choice:active {
      transform: scale(0.98);
    }
    #stats {
      margin-top: 18px;
      font-size: 13px;
      color: #b3b3ff;
      border-top: 1px solid #33334a;
      padding-top: 10px;
    }
    .label {
      color: #ffb3e1;
    }
    input[type="text"], select {
      width: 100%;
      padding: 8px 10px;
      margin: 4px 0 10px;
      border-radius: 6px;
      border: 1px solid #444466;
      background: #151522;
      color: #f5f5ff;
      font-size: 14px;
    }
    #form-area {
      margin-bottom: 16px;
    }
  </style>
</head>
<body>
<div id="game">
  <h1>Slow-Burn Hearts</h1>
  <div id="chapter"></div>
  <div id="image"></div>
  <div id="text"></div>
  <div id="form-area"></div>
  <div id="choices"></div>
  <div id="stats"></div>
</div>

<script>
  const textEl = document.getElementById("text");
  const choicesEl = document.getElementById("choices");
  const statsEl = document.getElementById("stats");
  const chapterEl = document.getElementById("chapter");
  const imageEl = document.getElementById("image");
  const formArea = document.getElementById("form-area");

  const state = {
    name: "You",
    gender: "nonbinary",
    race: "your background",
    personality: "confident",
    crushName: "Aki",
    crushGender: "they",
    crushRace: "Japanese",
    crushPersonality: "soft, easily flustered",
    yName: "Ren",
    yVibe: "sweet, helpful, always around",
    friend1: "Maya",
    friend2: "Leo",
    affectionCrush: 0,
    affectionYandere: 0,
    route: null,
    flags: {}
  };

  function setChapter(t) {
    chapterEl.textContent = t || "";
  }

  function setImage(url) {
    imageEl.style.backgroundImage = url ? `url("${url}")` : "none";
  }

  function setText(t) {
    textEl.textContent = t;
  }

  function setChoices(options) {
    choicesEl.innerHTML = "";
    formArea.innerHTML = "";
    options.forEach(opt => {
      const btn = document.createElement("button");
      btn.className = "choice";
      btn.textContent = opt.label;
      btn.onclick = opt.onClick;
      choicesEl.appendChild(btn);
    });
  }

  function updateStats() {
    statsEl.innerHTML =
      `<span class="label">Crush (${state.crushName}) affection:</span> ${state.affectionCrush} &nbsp;|&nbsp; ` +
      `<span class="label">Yandere (${state.yName}) affection:</span> ${state.affectionYandere}`;
  }

  // ---------- SETUP FORM ----------

  function setupScreen() {
    setChapter("Prologue — Setup");
    setImage("https://images.pexels.com/photos/462162/pexels-photo-462162.jpeg?auto=compress&cs=tinysrgb&w=800"); // generic sky/courtyard
    setText(
`Welcome to Slow-Burn Hearts.

You’re the one in control.
Your crush is soft and easily flustered.
Your “perfect” friend might be a little too obsessed.

First, let’s set who everyone is.`
    );

    formArea.innerHTML = `
      <label>Your name:</label>
      <input type="text" id="f-name" placeholder="Your name" />

      <label>Your gender:</label>
      <select id="f-gender">
        <option value="female">Female</option>
        <option value="male">Male</option>
        <option value="nonbinary" selected>Nonbinary</option>
      </select>

      <label>Your cultural background:</label>
      <input type="text" id="f-race" placeholder="e.g. Indian, Filipino, etc." />

      <label>Your personality:</label>
      <select id="f-personality">
        <option value="soft">Soft</option>
        <option value="confident" selected>Confident</option>
        <option value="quiet">Quiet</option>
        <option value="chaotic">Chaotic</option>
        <option value="shy">Shy</option>
        <option value="sarcastic">Sarcastic</option>
      </select>

      <hr style="border-color:#33334a; margin:10px 0;">

      <label>Crush's name:</label>
      <input type="text" id="f-crush-name" placeholder="Crush name" />

      <label>Crush's gender:</label>
      <select id="f-crush-gender">
        <option value="female">Female</option>
        <option value="male">Male</option>
        <option value="nonbinary" selected>Nonbinary</option>
      </select>

      <label>Crush's cultural background:</label>
      <input type="text" id="f-crush-race" placeholder="e.g. Japanese, Korean, etc." />

      <label>Crush's personality:</label>
      <select id="f-crush-personality">
        <option value="gentle">Gentle</option>
        <option value="bold">Bold</option>
        <option value="mysterious">Mysterious</option>
        <option value="funny">Funny</option>
        <option value="calm" selected>Calm</option>
        <option value="ambitious">Ambitious</option>
      </select>

      <hr style="border-color:#33334a; margin:10px 0;">

      <label>Hidden yandere friend's name:</label>
      <input type="text" id="f-y-name" placeholder="Yandere friend name" />

      <label>Friend 1 name:</label>
      <input type="text" id="f-f1" placeholder="Friend 1" />

      <label>Friend 2 name:</label>
      <input type="text" id="f-f2" placeholder="Friend 2" />
    `;

    setChoices([
      {
        label: "Start story",
        onClick: () => {
          const n = document.getElementById("f-name").value || "You";
          const g = document.getElementById("f-gender").value;
          const r = document.getElementById("f-race").value || "your background";
          const p = document.getElementById("f-personality").value;

          const cn = document.getElementById("f-crush-name").value || "Aki";
          const cg = document.getElementById("f-crush-gender").value;
          const cr = document.getElementById("f-crush-race").value || "Japanese";
          const cp = document.getElementById("f-crush-personality").value;

          const yn = document.getElementById("f-y-name").value || "Ren";
          const f1 = document.getElementById("f-f1").value || "Maya";
          const f2 = document.getElementById("f-f2").value || "Leo";

          state.name = n;
          state.gender = g;
          state.race = r;
          state.personality = p;
          state.crushName = cn;
          state.crushGender = cg;
          state.crushRace = cr;
          state.crushPersonality = cp + ", easily flustered";
          state.yName = yn;
          state.friend1 = f1;
          state.friend2 = f2;
          state.affectionCrush = 0;
          state.affectionYandere = 0;
          state.flags = {};
          state.route = null;

          chapterOne();
        }
      }
    ]);
    updateStats();
  }

  // ---------- CHAPTER 1 ----------

  function chapterOne() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/2078266/pexels-photo-2078266.jpeg?auto=compress&cs=tinysrgb&w=800"); // school courtyard
    setText(
`It’s the first week of term.

You’re in the courtyard, half scrolling your phone, half zoning out.
The air is warm, the sky is soft, and your brain is somewhere else entirely.

Then you see them — ${state.crushName}.

A ${state.crushRace} student with a ${state.crushPersonality} energy that somehow pulls your eyes every time.

They’re laughing with friends, cheeks a little pink from the sun.
You look away before they catch you staring… but it’s too late.

Their gaze brushes yours. They pause. And then they actually hold it.`
    );
    setChoices([
      {
        label: "Hold their gaze and give a small, confident smile.",
        onClick: () => {
          state.affectionCrush += 2;
          sceneSmileBack();
        }
      },
      {
        label: "Look away like you weren’t staring at all.",
        onClick: () => {
          sceneLookAway();
        }
      }
    ]);
    updateStats();
  }

  function sceneSmileBack() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/2896499/pexels-photo-2896499.jpeg?auto=compress&cs=tinysrgb&w=800"); // soft light
    setText(
`You don’t flinch.

You let the moment stretch, then give a small, deliberate smile.
Not huge. Not awkward. Just… sure of yourself.

${state.crushName} blinks, clearly not expecting that.
Their friends say something, but they’re not listening anymore.

They murmur a quick excuse and walk toward you.

Your heart doesn’t race.
You’re in control. That’s how you like it.`
    );
    setChoices([
      {
        label: "Stay relaxed and wait for them to speak first.",
        onClick: () => {
          state.affectionCrush += 1;
          sceneCrushApproach();
        }
      },
      {
        label: "Tilt your head and greet them before they can.",
        onClick: () => {
          state.affectionCrush += 2;
          sceneCrushApproachDominant();
        }
      }
    ]);
    updateStats();
  }

  function sceneLookAway() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/374748/pexels-photo-374748.jpeg?auto=compress&cs=tinysrgb&w=800"); // bench/phone
    setText(
`You drop your gaze to your phone like it’s suddenly the most fascinating thing in the world.

Your chest tightens with that familiar mix of curiosity and self-protection.
You tell yourself it’s better this way.

But when you glance up again, ${state.crushName} is no longer with their group.

They’re walking toward you.

So much for staying invisible.`
    );
    setChoices([
      {
        label: "Pretend to be surprised when they reach you.",
        onClick: () => {
          sceneCrushApproach();
        }
      },
      {
        label: "Look up calmly, like you expected them.",
        onClick: () => {
          state.affectionCrush += 1;
          sceneCrushApproachDominant();
        }
      }
    ]);
    updateStats();
  }

  function pronounThey(g) {
    if (g === "male") return "he";
    if (g === "female") return "she";
    return "they";
  }
  function pronounThem(g) {
    if (g === "male") return "him";
    if (g === "female") return "her";
    return "them";
  }
  function pronounTheir(g) {
    if (g === "male") return "his";
    if (g === "female") return "her";
    return "their";
  }

  function sceneCrushApproach() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/1133957/pexels-photo-1133957.jpeg?auto=compress&cs=tinysrgb&w=800"); // close-up vibe
    const they = pronounThey(state.crushGender);
    setText(
`“Hey,” ${they} say, stopping in front of you.

Up close, ${state.crushName} looks even softer — eyes a little unsure, shoulders slightly tense.
They’re trying to act casual, but you can see the nerves.

“Um… you’re ${state.name}, right? We had class together last year.”`
    );
    setChoices([
      {
        label: "“Yeah. I remember you.” (steady, confident)",
        onClick: () => {
          state.affectionCrush += 1;
          sceneSitDown();
        }
      },
      {
        label: "“Maybe. Depends who’s asking.” (teasing)",
        onClick: () => {
          state.affectionCrush += 2;
          sceneSitDownTease();
        }
      }
    ]);
    updateStats();
  }

  function sceneCrushApproachDominant() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/2896499/pexels-photo-2896499.jpeg?auto=compress&cs=tinysrgb&w=800");
    const they = pronounThey(state.crushGender);
    setText(
`You look up before ${they} can speak.

“Hey,” you say first, voice calm. “You’re ${state.crushName}, right? From last year.”

${state.crushName} blinks, thrown off for a second, then nods quickly.

“Y-yeah. That’s me. I was actually gonna say hi to you.”`
    );
    setChoices([
      {
        label: "“Then sit.” (pat the spot next to you)",
        onClick: () => {
          state.affectionCrush += 2;
          sceneSitDownDominant();
        }
      },
      {
        label: "“So, what took you so long?” (smirk)",
        onClick: () => {
          state.affectionCrush += 2;
          sceneSitDownTease();
        }
      }
    ]);
    updateStats();
  }

  function sceneSitDown() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/2078266/pexels-photo-2078266.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`${state.crushName} smiles, relieved.

They sit beside you — not too close, not too far.
Just close enough that you can feel the warmth of them.

The conversation starts awkward, then slowly smooths out.
You learn they’re quieter than they look. Thoughtful. Easy to fluster.

And they learn that you’re… not easily shaken.`
    );
    setChoices([
      {
        label: "Gently steer the conversation and keep them talking.",
        onClick: () => {
          state.affectionCrush += 1;
          sceneFriendIntro();
        }
      }
    ]);
    updateStats();
  }

  function sceneSitDownTease() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/374748/pexels-photo-374748.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`Your teasing throws them off, but in a good way.

${state.crushName} laughs, cheeks a little pink.
They sit beside you, shoulders slightly hunched like they’re trying to make themselves smaller.

You don’t let them.

You keep the conversation moving, asking questions, nudging them out of their shell.
Every time you lean in, they get a little more flustered — but they don’t pull away.`
    );
    setChoices([
      {
        label: "Keep the upper hand, but soften your tone a bit.",
        onClick: () => {
          state.affectionCrush += 2;
          sceneFriendIntro();
        }
      }
    ]);
    updateStats();
  }

  function sceneSitDownDominant() {
    setChapter("Chapter 1 — First Spark");
    setImage("https://images.pexels.com/photos/2078266/pexels-photo-2078266.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You pat the spot next to you.

“Sit,” you say, not unkindly — just sure.

${state.crushName} hesitates for half a second, then obeys with a tiny, flustered smile.
They’re clearly not used to someone taking the lead like this.

But they don’t seem to hate it.`
    );
    setChoices([
      {
        label: "Ask them about their day like you’ve already decided they’re staying.",
        onClick: () => {
          state.affectionCrush += 2;
          sceneFriendIntro();
        }
      }
    ]);
    updateStats();
  }

  // ---------- CHAPTER 2: FRIENDS + YANDERE INTRO ----------

  function sceneFriendIntro() {
    setChapter("Chapter 2 — New Orbits");
    setImage("https://images.pexels.com/photos/935835/pexels-photo-935835.jpeg?auto=compress&cs=tinysrgb&w=800"); // group
    setText(
`Lunch becomes a pattern.

Somehow, ${state.crushName} keeps finding their way to your table.
Sometimes they bring food. Sometimes they just bring their flustered little self and let you lead the conversation.

One afternoon, your friend group joins you.

${state.friend1} drops their bag on the table. “You’re collecting strays again, ${state.name}?”
${state.friend2} grins. “This one’s cute, though.” 

${state.crushName} nearly chokes on their drink.

And then there’s ${state.yName}.

They slide into the seat beside you like they’ve always belonged there.
Warm smile. Soft eyes. The perfect, harmless friend.

They greet everyone easily — but their gaze lingers on you a little too long.`
    );
    setChoices([
      {
        label: "Introduce everyone and keep control of the conversation.",
        onClick: () => {
          state.affectionCrush += 1;
          state.affectionYandere += 1;
          sceneYandereSoft();
        }
      },
      {
        label: "Watch quietly and see how ${state.yName} acts around ${state.crushName}.",
        onClick: () => {
          state.affectionYandere += 2;
          sceneYandereSoft();
        }
      }
    ]);
    updateStats();
  }

  function sceneYandereSoft() {
    setChapter("Chapter 2 — New Orbits");
    setImage("https://images.pexels.com/photos/373543/pexels-photo-373543.jpeg?auto=compress&cs=tinysrgb&w=800"); // hallway
    setText(
`${state.yName} is perfect.

They laugh at the right moments, ask gentle questions, and never interrupt you.
They’re sweet to ${state.crushName}, friendly to your friends, and always just close enough to you.

But you start to notice things.

They already know what classes you have.
They know your schedule.
They know which snacks you like, which bench you sit on, which hallway you cut through.

You don’t remember telling them all of that.`
    );
    setChoices([
      {
        label: "Brush it off. They’re just observant… right?",
        onClick: () => {
          state.affectionYandere += 1;
          sceneFestivalInvite();
        }
      },
      {
        label: "File it away. You like control. You don’t like surprises.",
        onClick: () => {
          state.flags.suspicious = true;
          sceneFestivalInvite();
        }
      }
    ]);
    updateStats();
  }

  // ---------- CHAPTER 3: FESTIVAL (ROUTE SPLIT) ----------

  function sceneFestivalInvite() {
    setChapter("Chapter 3 — Festival Night");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800"); // festival
    setText(
`A few weeks later, the school announces a night festival.

Lanterns. Food stalls. Music. Crowds.
The kind of place where everything feels a little more intense than usual.

After class, ${state.crushName} walks up to you, fidgeting with their sleeve.

“Um… are you going to the festival?” they ask, eyes flicking up to yours and away again.

Before you can answer, ${state.yName} appears at your other side, smiling.

“I was going to ask you the same thing,” they say. “We should all go together.”`
    );
    setChoices([
      {
        label: "Look at ${state.crushName} first. “I’ll go if you’re going.”",
        onClick: () => {
          state.affectionCrush += 2;
          state.route = "crush";
          sceneFestivalCrushRoute();
        }
      },
      {
        label: "Smile at ${state.yName}. “You’re planning it already, aren’t you?”",
        onClick: () => {
          state.affectionYandere += 2;
          state.route = "yandere";
          sceneFestivalYandereRoute();
        }
      },
      {
        label: "Say you’ll go with the whole friend group and see what happens.",
        onClick: () => {
          state.route = "mixed";
          sceneFestivalMixed();
        }
      }
    ]);
    updateStats();
  }

  // ---------- CRUSH ROUTE ----------

  function sceneFestivalCrushRoute() {
    setChapter("Chapter 3 — Festival Night (Crush Route)");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`Festival night.

Lanterns glow overhead, painting everything in warm gold.
The air smells like grilled food and sugar and something electric.

You arrive with the group, but you naturally drift toward ${state.crushName}.
They keep glancing at you like they’re not sure they’re allowed to stare.

You decide for them.`
    );
    setChoices([
      {
        label: "Take their wrist gently. “Walk with me.”",
        onClick: () => {
          state.affectionCrush += 2;
          sceneCrushAlone();
        }
      },
      {
        label: "Lean close and ask what they want to do first.",
        onClick: () => {
          state.affectionCrush += 1;
          sceneCrushAlone();
        }
      }
    ]);
    updateStats();
  }

  function sceneCrushAlone() {
    setChapter("Chapter 4 — Under Lanterns");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You pull ${state.crushName} away from the noise, weaving through the crowd until you find a quieter path lined with lanterns.

They’re a little breathless, a little pink.

“You always do that,” they mumble.

“Do what?” you ask.

“Just… decide. And I just… follow.”`
    );
    setChoices([
      {
        label: "“You don’t seem to mind.” (smirk)",
        onClick: () => {
          state.affectionCrush += 2;
          sceneCrushLantern();
        }
      },
      {
        label: "“If you ever want to lead, I’ll let you.”",
        onClick: () => {
          state.affectionCrush += 1;
          sceneCrushLantern();
        }
      }
    ]);
    updateStats();
  }

  function sceneCrushLantern() {
    setChapter("Chapter 4 — Under Lanterns");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You stop under a cluster of lanterns, the light soft on their face.

${state.crushName} looks up at you, eyes wide, nervous, hopeful.

“I… like being around you,” they say quietly.
“It’s like… you always know what to do. And I just… feel safe.”`
    );
    setChoices([
      {
        label: "Step closer, tilt their chin up with your fingers.",
        onClick: () => {
          state.affectionCrush += 2;
          sceneCrushKiss();
        }
      },
      {
        label: "Brush a strand of hair from their face and hold their gaze.",
        onClick: () => {
          state.affectionCrush += 1;
          sceneCrushKiss();
        }
      }
    ]);
    updateStats();
  }

  function sceneCrushKiss() {
    setChapter("Chapter 5 — First Kiss");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You close the distance slowly, giving them time to pull away.

They don’t.

Your hand finds their jaw, thumb resting lightly against their skin.
They’re trembling, but they’re not afraid.

“Can I?” you ask, even though you already know the answer.

They nod, barely.

The kiss is soft at first — hesitant, warm, a little clumsy.
Then they relax into you, letting you guide the pace, the angle, everything.

When you finally pull back, their cheeks are flushed, eyes shining.

“I’m… really in trouble, aren’t I?” they whisper.

You smile.

“Yeah,” you say. “You are.”`
    );
    setChoices([
      {
        label: "Stay with them under the lanterns, talking until the night blurs.",
        onClick: () => {
          sceneCrushLoveScene();
        }
      }
    ]);
    updateStats();
  }

  function sceneCrushLoveScene() {
    setChapter("Chapter 6 — Quiet Gravity");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You don’t rush anything.

You just stay there with them — talking, teasing, letting your shoulders brush, letting your hands find each other again and again.

The world shrinks to the sound of their voice and the way they look at you like you’re something they’ve been waiting for.

Later, when the festival is almost over, you walk them home.
You don’t need to say what this is.

You both already know.

That night, you fall asleep replaying the way they melted under your touch.

ENDING: Crush Route — Soft Obedience, Warm Control ❤️`
    );
    setChoices([
      {
        label: "Play again from the start",
        onClick: setupScreen
      }
    ]);
    updateStats();
  }

  // ---------- YANDERE ROUTE ----------

  function sceneFestivalYandereRoute() {
    setChapter("Chapter 3 — Festival Night (Yandere Route)");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`Festival night.

You arrive with the group, but ${state.yName} is glued to your side from the start.
They hand you snacks before you even ask, steer you away from crowded spots, keep you in their orbit.

They’re sweet. Almost too sweet.

Every time you glance around for ${state.crushName}, you catch ${state.yName} watching you instead.`
    );
    setChoices([
      {
        label: "Let them lead you around and see how far this goes.",
        onClick: () => {
          state.affectionYandere += 2;
          sceneYandereAlone();
        }
      },
      {
        label: "Casually ask where ${state.crushName} went.",
        onClick: () => {
          state.affectionYandere += 1;
          state.flags.yJealous = true;
          sceneYandereAlone();
        }
      }
    ]);
    updateStats();
  }

  function sceneYandereAlone() {
    setChapter("Chapter 4 — Off the Path");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`${state.yName} guides you away from the main path, toward a quieter corner of the festival.

Lantern light flickers over their face, making their smile look softer than ever.

“You’re always surrounded by people,” they say lightly.
“I like it when it’s just us.”`
    );
    setChoices([
      {
        label: "“You planned this, didn’t you?” (half-teasing, half-serious)",
        onClick: () => {
          state.affectionYandere += 2;
          sceneYandereReveal();
        }
      },
      {
        label: "“You really like having me to yourself, huh?”",
        onClick: () => {
          state.affectionYandere += 2;
          sceneYandereReveal();
        }
      }
    ]);
    updateStats();
  }

  function sceneYandereReveal() {
    setChapter("Chapter 4 — Off the Path");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    let extra = "";
    if (state.flags.yJealous) {
      extra = `\nTheir smile flickers for a second when you mention ${state.crushName}, but it’s gone so fast you almost doubt you saw it.`;
    }
    setText(
`${state.yName} laughs softly.

“Maybe,” they say. “You’re… important to me. I like knowing where you are. That you’re okay.”

You think back to all the times they just “happened” to be nearby.
All the little things they knew without you telling them.${extra}

They step a little closer.

“Is that… weird?” they ask, voice gentle. “That I pay that much attention?”`
    );
    setChoices([
      {
        label: "“It’s intense. But I don’t hate it.”",
        onClick: () => {
          state.affectionYandere += 2;
          sceneYandereCloser();
        }
      },
      {
        label: "“You’re a bit of a stalker, you know that?” (said softly)",
        onClick: () => {
          state.affectionYandere += 1;
          state.flags.calledStalker = true;
          sceneYandereCloser();
        }
      }
    ]);
    updateStats();
  }

  function sceneYandereCloser() {
    setChapter("Chapter 5 — Soft Obsession");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    let lineExtra = "";
    if (state.flags.calledStalker) {
      lineExtra = `${state.yName} winces playfully. “Only for you,” they say. “I don’t care this much about anyone else.”\n\n`;
    }
    setText(
`${lineExtra}${state.yName} steps close enough that you can feel their breath.

“I notice everything about you,” they murmur.
“How you walk. When you’re tired. When you’re pretending you’re fine.”

Their eyes are soft, but there’s something sharp underneath.
Not dangerous. Just… consuming.

“You always act like you’re in control,” they say. “I like that about you.”

They tilt their head.

“But sometimes… I wonder what you’d look like if you let someone else obsess over you for once.”`
    );
    setChoices([
      {
        label: "Hook a finger in their collar and pull them closer.",
        onClick: () => {
          state.affectionYandere += 2;
          sceneYandereKiss();
        }
      },
      {
        label: "Rest your hand on their cheek and study them.",
        onClick: () => {
          state.affectionYandere += 1;
          sceneYandereKiss();
        }
      }
    ]);
    updateStats();
  }

  function sceneYandereKiss() {
    setChapter("Chapter 5 — Soft Obsession");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You close the gap between you in one smooth motion.

${state.yName} freezes for a heartbeat, then melts — completely.
Their hands curl into your jacket, holding on like you might disappear.

The kiss is deeper than you expected.
Not wild, but intense — like they’ve been holding this in for a long time.

When you pull back, their eyes are bright, almost shining.

“I’d do anything for you,” they whisper.
It sounds sweet.

It also sounds like a promise you should take seriously.`
    );
    setChoices([
      {
        label: "Let them stay close, their head resting against your shoulder.",
        onClick: () => {
          sceneYandereLoveScene();
        }
      }
    ]);
    updateStats();
  }

  function sceneYandereLoveScene() {
    setChapter("Chapter 6 — Willing Surrender");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`You don’t ask them to step back.

You let them stay pressed against you as the festival noise fades into a distant blur.
They talk in a low voice about little things — your habits, your expressions, the way you tilt your head when you’re thinking.

They’ve been watching you for a long time.

It should be unsettling.
Instead, it feels like being seen in a way no one else has bothered to.

Later, when you walk home together, they keep brushing your hand with theirs until finally you just take it.

Their fingers tighten around yours like they’ve been waiting their whole life for that.

ENDING: Yandere Route — Soft Obsession, Willing Surrender 🖤`
    );
    setChoices([
      {
        label: "Play again from the start",
        onClick: setupScreen
      }
    ]);
    updateStats();
  }

  // ---------- MIXED ROUTE ----------

  function sceneFestivalMixed() {
    setChapter("Chapter 3 — Festival Night (Mixed)");
    setImage("https://images.pexels.com/photos/573552/pexels-photo-573552.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`Festival night turns into chaos in the best way.

You bounce between stalls with ${state.friend1} and ${state.friend2}, drag ${state.crushName} into games they’re too shy to start, and let ${state.yName} hover at your side like a quiet shadow.

You feel two different kinds of gravity pulling at you.

${state.crushName}, soft and nervous, always looking to you for direction.
${state.yName}, sweet and steady, always one step ahead of your needs.

At some point, you realize you’re going to have to choose.`
    );
    setChoices([
      {
        label: "Ask ${state.crushName} to walk with you alone.",
        onClick: () => {
          state.route = "crush";
          state.affectionCrush += 2;
          sceneCrushAlone();
        }
      },
      {
        label: "Let ${state.yName} pull you away from the group.",
        onClick: () => {
          state.route = "yandere";
          state.affectionYandere += 2;
          sceneYandereAlone();
        }
      }
    ]);
    updateStats();
  }

  // ---------- TITLE ----------

  function titleScreen() {
    setChapter("");
    setImage("https://images.pexels.com/photos/2078266/pexels-photo-2078266.jpeg?auto=compress&cs=tinysrgb&w=800");
    setText(
`Slow-Burn Hearts

A dominant lead.
A soft, flustered crush.
A sweet friend who might be watching a little too closely.

Your choices decide who you end up with — and how much of yourself you give away.`
    );
    setChoices([
      {
        label: "Begin",
        onClick: setupScreen
      }
    ]);
    updateStats();
  }

  titleScreen();
</script>
</body>
</html>
# code
