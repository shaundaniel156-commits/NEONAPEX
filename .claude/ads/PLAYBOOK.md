# S&N Devs ad playbook (from Mark's study notes + the agent prompt). Follow for every ad/poster.

## Order of work (never skip; if a step is skipped, say so in one line)
1. Learn client: use the site; record real facts, exact wording, logo SVG, hex colours, fonts.
   Unprovable claims ("best", "largest") become a stance ("We say...") or a dare. Name no competitor.
2. PLAN.md before building: audience, ONE message, length, platform + ratio, ONE action;
   60/30/10 colour split (accent only where the eye must go), max 2 fonts;
   script table: line | timing | on screen | highlighted caption words.
   -> STOP and wait for approval. Script changes go into the plan first, then the build.
3. Script: hook in first 3 s (tension/dare, result first, first frame = thumbnail);
   ABCD: Attention, Brand early (seen AND said), Connection (feel something), Direction (one CTA);
   one idea per sentence; ~140-150 wpm (slower for non-native English); 30 s = 60-75 words;
   show, don't claim (each fact on screen when said). Offer 3-5 hook variants on one locked body.
4. Voice: audition 3-4 voices on the same line, user picks; full take via /with-timestamps;
   verify word for word with speech-to-text. Never print keys.
5. Build in code (Remotion or equivalent), 30 fps, 1080x1920: every cut/animation/caption from
   word timestamps. Footage: client's own first, then licensed stock filmed in the right place;
   Ken Burns on stills; match cuts. Picture changes every 2-4 s under VO, one moment breathes.
   Captions designed in: word-by-word, key words in accent, >= 40 px, outside UI zones
   (top ~250 px, bottom ~420 px, right ~120 px; never at the bottom edge); 5-10 words/s max.
   One ease family (out-cubic), slow and confident; one transition language; no glitch/particles/flashy wipes.
   Editing: Murch order emotion > story > rhythm > eye trace > 2D > 3D; cut on action; J/L-cuts; eye trace.
   Stills of every scene + contact sheet BEFORE full render; fix overlaps, clipped text, empty frames, late visuals.
6. Sound: voice HPF ~85 Hz, small presence lift ~3.5 kHz, light compression;
   music 18-24 dB under voice (sidechain duck), thin it where VO is dense; cut music dead before the
   payoff line (silence before impact); SFX only on key moments, peak ON the cut, -12 to -18 dB;
   risers stop hard on the downbeat; real sounds feel human. Music by precise mood words;
   tempos: social 110-128, explainer 90-115, calm 60-80 BPM. Licence must cover paid ads on all channels.
   Master -14 LUFS integrated, true peak <= -1 dBTP, AAC 192k 48 kHz, +faststart;
   measure: ffmpeg -i out.mp4 -af ebur128=peak=true -f null -
7. Deliver: final MP4, thumbnail, SRT matching final audio, LIBRARY.md (every asset: source, licence, use).

## Hard rules
- Never post/upload/publish. Deliver files only. Never sign in or type passwords.
- Licensed assets only. ASK before downloading anything new.
- Fictional demo data on screen.
- Git: user's standing instruction for this session overrides the prompt: no commits or pushes unless the user says so.

## Anti-slop checklist (run before delivering)
1. One idea in one line? 2. First frame stops a thumb with sound off? 3. Every shot specific to S&N,
not anyone's ad? 4. Cuts serve emotion, then story, then rhythm? 5. Hits on cuts, silence somewhere?
6. Brand seen and heard early? 7. Exactly one next step?
