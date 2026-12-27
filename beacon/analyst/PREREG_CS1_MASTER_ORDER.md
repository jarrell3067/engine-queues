# PRE-REGISTRATION — CS1 fixed master draw order (v1) — analyst, 2026-12-27 10:55 PST
Decision: Matt 10:52 12-27 (option b). Written BEFORE the order is computed. Code commits this file unchanged and records its sha256 in CODE_STATUS before computing anything; any change after that is a new version (v2) with a new sha.

1. Population: the 199,959 Kepler q1_q17_dr25_stellar rows with a kepmag, sorted by KIC ascending (file sha recorded at first use).
2. Seed: SEED = int(sha256(b"BEACON-CS1-MASTER-ORDER-v1").hexdigest()[:8], 16). Fixed here; not chosen by looking at any output. Order = numpy.random.default_rng(SEED).permutation(199959) applied to the sorted list (numpy version recorded at first use).
3. Uniformity checks (run once on the computed order, before first use; all must pass, else stop and report — no re-seeding):
   a. Bijection: every KIC appears exactly once.
   b. Taking the first 18,000 ranks that are eligible today: two-sample KS test vs the whole eligible pool, on kepmag, Teff, log g and KIC number; each p ≥ 0.001 (4 tests; Bonferroni ~0.004 overall).
   c. Same 18,000: share in each Kepler CCD module (channel) vs the eligible pool, chi-square p ≥ 0.001.
   d. Rank vs KIC: Spearman |rho| < 0.01 over all 199,959.
4. Day procedure: walk from the cursor; apply the eligibility rule and the SIMBAD pick rule exactly as in draw_cs1.py at sha <recorded at first use>; take the first 300 picked; skip and log ineligible ones with the reason; advance the cursor only when the day list is committed.
5. What does NOT change: the eligibility rule, the pick rule, the 300/day target, the night-draw caps, SIMBAD-WAIT, the IDIA fallback.
6. Why it is still a uniform random draw: the order is a uniform random permutation of a fixed population chosen before any outcome; eligibility does not depend on the order, so the eligible stars come up in a uniform random order, each once (sampling without replacement), as before. Only the day-to-day reshuffle is gone.
7. First use: the first CS1 draw after the build is applied (date recorded). Days drawn before it keep their old procedure (seed = draw date over the eligible set) and are marked so in the book.
