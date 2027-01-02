# Reintrish Language Koniungo (2026 Edition)
*by Emushi SAKURABA | ver 0.2.0*


>**Notation Rules:**  
>Uppercase letters denote words or phrases; lowercase letters denote specific spellings.  
>`N`: Noun  
>`V`: (Light) verb  
>`H`: Heavy verb  
>`U`: `u/e`  
>`A/B/C/...`: Noun phrase  
>`Xy/Yy/Zy/Wy/Py/Qy...`: Verb phrase ending in `y`, containing no unclosed `u/yu/e/ye`


    % LaTeX template formatting:
    % `...` -> \code{...}. 
    % Any chunk of letter(s) denote specific spellings in this language must be put inside of \eg{}, including those already inside \code{...}
    % -... -... -> \begin{numlist} \item ... \item ... \end{numlist}
    % Replace the the chapter headings and section numbering (X., X.Y., X.Y.Z.) with \section, \subsection, \subsubsection, and \paragraph, respectively.


---
## MORPHOSYNTAX

### 1. Syntactic Rules

1.0. This is an agglutinative language. The most fundamental part-of-speech is noun `N`. Nouns and verbs generally differ only structurally, not necessarily semantically.

1.1. In `N1N2`, `N1` is the genitive of `N2` (`N2` of `N1`, though it can simultaneously carry broader meanings). `N1N2` as a whole is equivalent to a single `N`. When there are multiple `N`s, they obey left-associativity.

1.2. `Ny` forms a `V`. `y` is the primitive verb.

1.3. In `V1V2`, `V2` is an argument of `V1`. When an `N` serves as an argument, it must be written as `Ny`. When there are multiple `V`s, they obey right-associativity. When `V` receives an argument, it returns (combined semantics of `V` and the argument, {contained percolated features}, `V` itself), where the third element is used only by a few special light verbs (currently only `ly/ćy`) to construct list/genitive sequences with a 'pseudo-left-associativity' property.

1.4. Operations between `N`s take precedence over operations between `V`s.

1.5. Structures of the form `leu XyU` constitute a heavy verb `H_X`. When `X` as a whole is a noun, it is written in brief form as `XU`; thus, a single verb `Ny` can form a heavy verb by changing `y` to `U`.

1.6. `H_X Yy` treats `X` as a unified verb, fills `Yy` as a whole into an argument of `X`, and supports closing the scope after `Yy`; it therefore differs from a light verb. The scope of a heavy verb is closed by `£` and opened by `U`; if `£U` is at the same level as `H`, it can serve as an argument separator. `HYy£U` is also a heavy verb.

1.7. `£` signifies a right parenthesis, though no letter `£` actually exists. Instead, whenever multiple letters belonging to `{u, y, e, o}` are directly adjacent, a `£` is considered to exist between every two adjacent letters, except that no `£` is considered to exist after `o`. If structures like `e£` or `u£` occur in a cluster analysed this way, the parenthesis is treated as closed on the spot. For non-default representations, a space must be added. Below, `£` is omitted according to this rule.

1.8. If two particle sequences parse to the same number of unclosed left parentheses and the same number of unclosed right parentheses respectively, and either both end in `y` or neither ends in `y`, then the two particle sequences are structurally equivalent. A particle closed on the spot is treated as a whole, rather than as having received an empty argument.

1.9. `Uy` is structurally equivalent to a single `y` in a sentence. Semantically, `u` corresponds to `y`, and `e` corresponds to `ey`; structurally, `u` and `e` are identical, and `y`, `ey`, and `uy` are identical.

1.10. `Hy` forms a light verb; `Ho` and `HYyo` form an `N`. Heavy verbs without same-level arguments, such as `leu XyU` and `NU`, are nominalised as `leu Xyo` and `NUo`, respectively. `H0 H1yU` can pass `H1` back as an argument to the higher-level heavy verb. `No` also forms an `N`.

1.11. Unclosed left parentheses automatically close before a full-stop or comma, and unclosed right parentheses close at the beginning of the entire sentence or at a anti-comma (`‘`). The `-y` attached to a noun at the end of a sentence may be omitted.

1.12. By special convention, hereafter `Nuy` is always treated as macro-expanded to `Neoy`. (does not affect `-yuy`.)

1.13. `Ho U/y` and `HYyo U/y` (excluding `No U/y`) mean the `H` reopens its scope, but the existence of `o` may have other effects, so it is different from `Hy`.

---
### 2. Cases

2.0. This is an ergative–absolutive language. For the genitive of a verbal noun without a primitive verb, such as `N1 N2`, `N1` is generally always the absolutive of `N2`. When a noun `N2` without specific definition of arguments becomes a predicate, it generally means '-'s `N2`' or 'do / be done with `N2`' instead of 'is `N2`'.

2.1. `u/y` indicates that the first argument following it is the first absolutive, the second argument (if any) is the second absolutive, and so on; `e/ey` indicates that the first argument following it is the ergative, the second argument (if any) is the first absolutive, and so on. Adding an absolutive to a verb that already has an $n$-th absolutive indicates the $(n+1)$-th absolutive; adding an ergative to a verb that already has an ergative indicates a causative (second ergative), and so on up to the $n$-th ergative. (Immediate closure of a particle does not mean an empty case slot is introduced.)

2.2. In multi-argument constructions, `e` and `u` can be mixed, forming patterns such as `Ne Xyu Yye Zyu Wyu Qyu Pye`. `yu/ye` indicates whether the next case is absolutive or ergative, respectively.

2.3. `ue` and `yue` are structurally equivalent to `u` and `yu`. What follows `H...ue` and `Nue` is a description of the predicate and does not occupy the standard case-filling sequence in 2.1. `Neu` and `Nu/e...yeu` are syntactically similar to `-ue`, except that what follows is an appositive to the predicate, which semantically shares arguments with the predicate.

2.4.1 If an argument begins directly with `y/ey/yu/ye/u/e + l(i/y/iy) + <space>` (`<preceding argument and its trailing y> + ul/el` or `<verb and its trailing y/u/e> + l`), then that argument is treated as a complement and does not occupy the standard case-filling sequence mentioned in 2.1.  `(y)ul` is followed by a complement corresponding to the preceding argument, while `(y)el` is followed by a complement of the successing argument. `(y)el A yul B` is equivalent to passing a keyword argument `(A=B)`.  A complement itself can take further complements by adding another `yul` after a `yul...` that is already a complement. 

2.4.2 `-liy` (often written briefly as `-li`, sometimes even as `-l`) denotes a 'be/become'-type complement, and `-ly` (abbreviated to `-l`) denotes a 'then-do'-type complement. Except that in `lyl/lel` and in keyword arguments the `-l` means `-li(y)`, `-l` in other cases means `-ly` by default.

2.5. If an argument is passed as `t(y)` and only `t(y)`, it indicates that this argument is skipped – it can be anything and we do not care – but it still occupies the slot. If the case occupied by `t` is the outermost ergative among all arguments, we can usually understand it as 'equivalent to not having been passed'.

2.6. For light verbs of the form `N1N2y/N1N2ey` and heavy verbs of the form `N1N2U` or `N1leuXyU`, the genitive `N1` is called the topic `T` of that (light/heavy) verb. The segmentation of `N1N2` is usually (but not necessarily) required such that `N2` is indivisible. When there is no `N1`, or in rigorous analysis that does not allow segmentation ambiguity, the topic is treated as `t`. `T` can *double-as* an argument of a light/heavy verb.

2.7.1. For heavy verbs closed in the `Ho` manner:
- If the final `U` of `H` is `e`, `yu Ty` is filled in as the last argument of `H` and occupies the case.
- If the final `U` of `H` is `u`, `ye Ty` is filled in as the last argument of `H` and occupies the case.

2.7.2. For heavy verbs closed in the `H...yo / <end of sentence>` manner:
- If `H...yo / <end of sentence>` already includes an absolutive argument, the semantic effect of `T` doubling-as a argument is as if filling in `ye Ty` as the last argument of `H`, without occupying the case.
- If `H...yo / <end of sentence>` does not include an absolutive argument, but includes at least one ergative argument, the semantic effect of `T` doubling-as a argument is as if filling in `yu Ty` as the last argument of `H`, without occupying the case.
- If `H...yo / <end of sentence>` includes neither an absolutive argument nor an ergative argument, the semantic effect of `T` is limited solely to the topic itself; it neither doubles-as nor occupies any case.

2.7.3. For light verbs, an `Hy` ending in `-yuy(l)` or an `Ny` whose following argument is not a complement, is evaluated for topic-filling behaviour as 'first normally passing an argument via `yu(l)/u`, then being closed by `yo / <end of sentence>`'. Similarly, an `Hy` ending in `-yey(l)` or an `Ney` whose following argument is not a complement is evaluated for topic-filling behaviour as 'first normally passing an argument via `ye(l)/e`, then being closed by `yo / <end of sentence>`'.

2.7.4. `Nyl` is evaluated for topic-filling behaviour as 'first normally passing a complement via `ul`, then being closed by `uo/yuo`'. Similarly, `Neyl` is evaluated for topic-filling behaviour as 'first normally passing a complement via `el`, then being closed by `eo/yeo`'.

*In the items above, 'argument / absolutive argument / ergative argument' all refer to arguments at the same level as `H`. 'Occupying' a case means: when the heavy verb is reopened after being closed, its subsequent arguments can no longer fill that case.*

2.8. If, among the arguments of a heavy verb, there are no further arguments after a `(y)el` complement before closure by `o / <end of sentence>` (or an `eyl` complement in a light verb), that complement is treated as a complement of the topic. Alternatively, a `(y)ul` at the very front of a heavy verb's argument sequence (or `-yl` in a light verb) is defined as always indicating a complement of the topic.

2.9. Combining 2.7 and 2.8, it follows that in phrases formed by `N1 N2eo` or `N1 N2eyl`, `N1` serves as the first absolutive; in `N1 N2uo` or `N1 N2yl`, `N1` serves as the first ergative. `N1 N2(e)y` with no argument is seen the same as `N1 N2` in the semantics of the genitive. 

2.10. When `No` forms an `N` and serves as a genitive, it plays a role similar to an adverbial, though syntactically it remains a noun. `No + u/y/e/ey` indicates that the following argument has 'ablative' semantics (in this language, meaning that the entity in that case moves away / disappears / is removed / is negated because of the action represented by `N`). (Verbs nominalised via `-o` must form `-oro + u/y/e/ey` to express the above meaning.)

2.11. Although the capacity for infinitely many arguments is reserved, most words only have one or two absolutives. Words can generally be used with only absolutive arguments supplied, and when there is no ergative (or when the sole ergative is equivalent to `t`), they behave like the middle voice. If a word receives more absolutives than defined, the additional absolutives semantically express 'then-do'-type complements (and can still take stacked complements), with no syntactic effect, as if temporarily extending the meaning of the absolutive. Arguments can also be freely added via 'keyword arguments'.

*A 'then-do' type complement means: the constituent the complement refers to, in a 'as a result' manner, acts as a topic of the phrase inside the complement as a whole.*    
*`No` cannot break left-associativity, hence in `N1o N2 V` the `N2` acts as an adverbial of `N2` instead of `V`.* 
*In rules 2.5 – end of Chapter 2, the `-ul/el/yl` notation also takes `-liy/li/ly` complements into account, as they are structuraly the same if considering its impact on other cases.* 

---
### 3. Copula Operator and Pipe Operators

3.0. `l` is the nominal core that forms the copula. `d/x/j` are called 'pipe operators'.

3.1. Semantically, `ly/lu` means 'exist in', 'be at', 'do / be done', or '-'s'; `dy/du` means 'do'; `dey/de` means 'be done'; `xy/xu/xey/xe` means 'be forced to / unfortunately do (or be done)'; `jy/ju/jey/je` means 'do to oneself'.

3.2. The words `d`, `x`, and `j` do not conform to the case-filling rules or genitives' doubling-as rules of the previous chapter. Besides, as `ly` (as well as `ćy/ćey` to be mentioned below) has a special effect on following arguments, its actual result may differ from applying `lu/ću/će` to the same arguments.

---
**Copula Operator `l`**

3.3. `l` is a more fundamental operator. It typically forms structures such as `(T) leu Xyu/ye Yyu/ye...` and `(T) le Pyeu Xyu/ye Qyu/ye`, where `X` is the verb-core, and `yu/ye Y`, `e P`, `yu/ye Q`, along with any further `ye/yu` added afterwards, pass arguments to the verb-core as if the verb-core and `l` formed a single whole. The absolutive, ergative, and topic mentioned above are all the absolutive, ergative, and topic of the verb-core as a whole (the verb-core internally may have its own absolutive, ergative, or topic, but `lu/le` always affects the absolutive, ergative, or genitive of the whole). The usage `le Pyeu X` is equivalent to placing the ergative `P` before the verb-core `X`.

3.4. In forming heavy verbs, the `leu XyU` construction is introduced primarily to treat an `N1yN2y` structure as a whole acting upon following arguments (simply changing the last `y` to `U` causes many problems, such as nominalising only `N2y` upon nominalisation). `N1N2y` can also use `T leu N1N2yu/ye` to treat `N1N2` as a whole and attach an overall topic to it, without the segmentation ambiguity of `TN1N2`.

3.5.1. `ly` can form pseudo-left-associativity with subsequent `-l`. It inspects the outermost-verb record in its argument's return value; if the outermost verb is another `-l`, introduce a genitive on the whole outermost verb (otherwise, operate on the whole argument as usual). If there are already multiple layers of `Nly`, subsequent genitive relations are updated synchronously. Thus, `Aly Bly Cly V` has a gentive structure of `(((A)(B))(C))(V)` (if the `V` is not `N0ly V0`; otherwise, `V` cannot receive the whole-argument operation). By contrast, `lu/ley` lacks the ability to access its argument's outermost verb; they always denote an operation on the whole.

3.5.2. In `N ly V`, `N` is the topic of `l` and can be used to express the genitive/topic of `V` as a whole (if the `V` is not `N0ly V0`), semantically similar to `N leu Vyo`, without suffering from the restriction of noun left-contraction; `N` can often semantically serve as the ergative/absolutive of `V` as a whole. `A ley Xy` means 'the genitive/topic of something done by / related to `X` as a whole is `A`'; `A ley ...` is frequently repurposed to express 'a topic that does not double-as an ergative or absolutive'.

3.5.3 `lu/leu ... yo` can nominalise a whole phrase.

3.6. `lyl/leyl` and `lul` are the light and heavy verbs connecting the topic of `l` with its `be/become` complement – that is, the copula in the usual sense. `lyl` and `leyl` have basically the same meaning (there is little difference between 'exist, then' and 'be existed-in, then'), and the shorter `lyl` is generally used. The inversion of `lyl/leyl` is `A lyl/leyl B -> lel B ye/yu A`.

---
**Pipe Operators `d/x/j`**

3.7. For the pipe particle `d`, the following brief forms are permitted:
- `A deu Xyeo-u/e ... -> A de Xyu/ye ...`;
- `A deu Xyuo-u/e ... -> A du Xyu/ye ...`.

The first case following `du/de` is always the verb-core (called the 'zeroth case'), and the topic of `d` always serves as the next ergative / outer first ergative of the verb-core as a whole (`du`) or the next absolutive / outer first absolutive of the verb-core as a whole (`de`). Although any `ye/yu` added afterwards is also passed to the verb-core, it does not cause semantic drift of the topic as in ordinary genitive assignment.

3.8. `A dey X(y)` means that `A` 'is acted upon by `X`', treating `A` as the absolutive of `X` as a whole. In `A de Xyu/ye ...`, `A` fills the next absolutive / outer first absolutive of `X`, and subsequent `yu` starts from the next case following `A`; the ergative is unaffected by `A`'s presence. `A dy X(y)` means that `A` 'does `X`', treating `A` as the ergative of `X` as a whole. In `A du Xye/yu ...`, `A` serves as the next ergative / outer first ergative of `X`, and any `ye` added afterwards follows after it; the absolutive is unaffected by `A`'s presence.

3.9. `j` has the same syntax as `d`. Although the semantics of `j` indicate that the participants of the first ergative and the first absolutive are the same thing, this does not mean both arguments are filled simultaneously in syntax. The first `ye` after `je` still indicates the first ergative, and the first `yu` after `ju` still indicates the first absolutive. This is mainly to express that having the same participant semantically in both cases does not mean the two arguments are completely identical, as well as to reserve an argument indicating the mode/pattern for later a list's action upon itself. `jyl` can mean 'do by oneself / on one's own'.

3.10. `x` has the same syntax as `d`, except that semantically it carries an 'adversative / involuntary' nuance, usually expressing doing something or having something done involuntarily or unfortunately. `xyl` can syntactically trivially express 'do while suffering / do as a victim'.

---

3.11. The standard SVO (EVA) sentence pattern is `N_E N_V y N_A` or nominalised `N_E N_V u N_A yo`, and the standard SOV (EAV) sentence pattern is `N_E du/lu N_A (ly/dey) Vo`. However, there are many other ways to express these.

3.12. A freer basic sentence pattern is `leu Aly Bly ... Xy Yy ... Zyu/ye Wyu/ye ... P(yo C)`, where the sentence-initial `leu` may be omitted. This allows sentences composed solely of `Ny`-form verbs without `Nu/Ne` forms, and `leu` can be added as needed as a standalone left parenthesis (even resembling *that* in English subordinate clauses). However, this usage does not completely replace `Nu/Ne`.

3.13. Adding `deo` after `T` indicates that `T` always doubles-as the first absolutive (forming a complement of the first absolutive if duplicated by a subsequent argument); adding `duo` indicates that it doubles-as the first ergative (forming a complement of the first ergative if duplicated by a subsequent argument); adding `lo` restores `T` to the original meaning of a topic, without specifying whether and which case it doubles-as. In such cases, if the verb's closure requires occupying a case different from the one specified by the above suffixes, `t` is treated as occupying the required case. Note: `du` and `de` can force same-level `ye/yu` constituents following them to bypass the ergative/absolutive forcibly occupied by the topic (because they have a built-in underlying closing effect), whereas `duo` and `deo` only control the genitive and do not have the ability to force the following verb to alter argument assignment. Therefore, when using `duo/deo`, both the topic and a following argument may represent the same case; in such instances, the genitive often represents a 'be / become'-type complement corresponding to that following case.

3.14. In 2.7.2, if the topic causes a content word to double-as – but not occupy – a certain case, and the closed verb is opened again, the argument that re-occupies that case represents a complement of that content word. (As in 3.13, the later-arriving element represents the complement, though the order of the topic and the argument differs in these two examples.)

3.15. `N1 lo N2` and `N1 N2` are similar in both meaning and syntax, but adding `lo` serves to emphasise the '... 's ...' meaning (without having any syntactic segmentation function). A `lo` with no preceding noun defaults to referring to the genitive of the higher-level verb (loosely speaking).

*The overall first ergative/absolutive of a compound verb is often equivalent or approximately equivalent to the next ergative/absolutive that its final verb would take. The overall second and higher ergatives/absolutives follow by analogy.*   
*Do not overuse `ly` when there is no ambiguity.*


---
## SEMANTIC BASICS

### 4. Person, Reference, and Tense/Aspect

4.1. Relative person and relative tense are used. A verb may overlay its arguments with a base layer of person and tense.

4.2. `v` means 'have'; `r` means 'be at / in'; `s` means 'towards' (abstract 'towards', whereas `ś` denotes physical 'towards'); `t` means 'about' / 'a matter of ...'.

4.3. `vay/ray/say/tay` respectively impart a past, present, future, or temporally-neutral colouring to their arguments.

4.4. The nouns `vo/ro/so/to` denote proximal, medial, distal, and wildcard reference, respectively.

4.5. The nouns `vao/rao/sao/tao` denote perfective (completed), progressive (ongoing), prospective (preparatory), and 'merely proposed', respectively.

4.6. The verbs `vy/ry/sy/ty` carry both their original basic meanings and their aspectual meanings. `bay` means 'be able to / can'. These tense/aspect verbs do not automatically indicate that the topic of the next verb is the same as that of the tense/aspect verb; to carry it over, one may use `-l/-ly`, since aspects are low-key complements of those physical directions.

4.7. `mi` is the first-person pronoun, `ria` is the second-person pronoun, and `sio` is the third-person pronoun. `milir` denotes the first-person plural, `vilir` denotes the first-and-second-person (inclusive) plural, `rialir` denotes the second-person plural, and `siolir` denotes the third-person plural. `vi` is a pronoun dedicated to imperative sentences.

4.8. `mil/vil/rial/siol` is a trivial noun meaning 'person from us(exc.)/us(inc.)/you(plu.)/them'. 

4.9. A common noun placed before a proper noun or pronoun acts as an appositive.

4.10. Because pronouns use relative reference, the same pronoun in different verb layers does not necessarily refer to the same entity. `lo + <pronoun>` can be used to carry over the reference from the previous layer. In colloquial speech, two pronouns can also be used consecutively, such as `sovo/siomi` in reported speech.

4.11. Tenses and aspects can have addition. Such as `vaysay` (would), `sayvy` (will have done), etc.

4.12. `k` denotes entry into or switching of tense/aspect (`ky` denotes the ingressive/inchoative punctual aspect of an action, e.g., `kyvy`: 'become completed'), and can also denote the boundary of a physical region.

4.13. In this language, the outermost tense is not marked unless necessary. 

---
### 5. Noun Classes

5.1. In principle, `N` by itself can only denote a class; only an article + noun can denote an instance. In our language, however, for conciseness, every `N` automatically adds an article when it becomes the genitive or argument of something else. Therefore, we add `hi` after a noun to indicate that it is a class and to input it into the higher level as a class.

5.2. Syntactically, `hi` removes automatic instantiation from the preceding noun as a whole and is called the 'anti-article'. When `hi` attaches to a non-single-letter noun, it is often shortened to `-i`.

5.3. When a word containing `hi/i` is followed by another noun without `hi/i`, or by `vo/ro/to/so`, `zu...yo`, etc., it becomes instantiable again.

5.4. `hi/i` may be omitted before `vo/ro/to/so` and `z`.

5.5. When `N(i) vo/ro/to/so`, `lo`, or a proper noun is used as a class, it means a class that contains this instance only.

5.6. If `N2` is a trivial noun, `N1i N2` denotes an `N2` belonging to `N1` (instance of the intersection of `N1` and `N2`). `N1i N2i` denotes intersection. `A(h)iu B(h)iyu Chiyo(hi)` denotes the union of `A`, `B`, and `C`.

5.7. `Nhin` returns a noun meaning 'something that is not in the class `N`' (`N1hini N2` means 'an `N2` that is not `N1`').

5.8. If a class is to be instantiated as an instance different from a current entity of the same name, it can end in `-io`. For example, 'a new sun' is expressed as `sori novio` or `novz sorio` (`sor`: sun; `nov`: something new).

5.9. When a class `Ni` in put in a 'be/become' complement, it means 'is a `N`'.

5.10. `mili/vili/riali/sioli` can form a class of 'persons of from us(exc.)/us(inc.)/you(plu.)/them'.

5.11. `Nismi` can denote a class broader than `Ni`.

---
### 6. Numerals, Relative Positions, etc.

6.1. Numerals are generally placed after nouns so that in the form `N1 + <numeral> + N2` it is clear that the numeral acts only on `N1`. Cardinal numerals are `Ni + <numeral>` (`i` is often omitted), and ordinal numerals are `N + ro/so + <numeral>`. The classifier construction is `<classifier/counter> + <numeral> + N`. Rules not used in formal/strict language: when a numeral is at the very front of a noun phrase, it applies to the entire noun phrase.

6.2. Reading numbers: (incomplete)

6.3. `vo/ro/so/to` is usually placed after nouns when specifying an instance. Similar to numerals, when `vo/ro/so/to` is at the very front of a noun phrase, it may apply to the entire noun phrase.

6.4. Prepositional roots must take `-ry/-sy/-ty/-śy/-oy` to be transitive in a 'relative to' manner. Directly adding `-y` usually cannot express a relative relation.

6.5. `A anry/anoy B` means '`A` is inside `B`', and `A ēxry/ēxoy B` means '`A` is outside `B`'. Standalone `A ēx` and `A an` mean '`A` is outside / inside'. To express 'the outside / inside of `A`', one needs to use `ēxry A` and `anry A`; to use a noun phrase, one needs to use `A re-ēxyo` and `A re-anyo`, or `ēxru Ayo` and `anru Ayo`. `då` means below/downward and `sop` means above/upward, with similar usage. (Note: `dåruz` means 'upper / above', and `sopruz` means 'lower / below' – the presence of `-uz` results in the change of meaning.)

6.6. The ablative can often express implicit negation; for example, `forp` means 'banning / prohibition', and `forpoy` means 'to prohibit / to forbid (from)'. The first argument of `Nou` denotes the thing eliminated or moved away, and the second argument denotes another thing replacing it as a result of that action.

---
### 7. Punctuations

7.1. The end of a complete sentence can only be a full-stop.

7.2. In this language, the question mark `?` and exclamation mark `!` are equivalent to light verbs, do not serve to segment sentences, and are placed at the beginning of an interrogative sentence or interrogative clause.

7.3. Regarding 1.11, we consider full-stops and commas to have an inexhaustible supply of right parentheses. When additional constituents follow after a comma, we see the heavy verb(s) closed by the comma as nominalised and able to be a genitive.

7.4. There is also an anti-comma `‘` that can pair with a comma. Unpaired `,` closes all unclosed parentheses before it. But when paired as `‘...,`, the comma closes only the unclosed parentheses within the paired region without affecting anything before the anti-comma, effectively making `‘...,` form a nominalised whole. 

7.5. Double anti-commas and double commas form quotation marks: `‘‘...,,`. 

7.6. The comma in this language functions more like a parenthesis closer. For ordinary rhythmic pause markers, en-dashes (between words) and hyphens (within words) are used; neither of these two symbols has any effect on syntax.  

7.7. However, using commas to close parentheses is generally not recommended, since they are hard to vocally distinguish.


---
## FEATURE PERCOLATION AND ITS USAGE

For a feature `F`, its percolator is denoted `P_F`. If a constituent contains a `P_F` marker, the head of that constituent carries the `P_F` marker, and the head of that head likewise carries `P_F`, so that all outer heads continue to carry `P_F` until it is acted upon by a discharger (denoted `D_F`) as a head.

---
### 8. Lists

8.1. A list is a percolator `P_L`. When a list acts as a head upon a non-list, each item acts distributively. Any non-list head acting upon a list also acts distributively on each item and returns a list that continues to carry `P_L`. The list discharger `D_L` is called the anti-list.

8.2.1 `Nćy` can form pseudo-left-associativity with subsequent `-l/ć`. It is defined as: inspect the outermost-verb record in its argument's return value; if it is `-l/ćey`, build a list (`-l`) or an anti-list (`-ćey`) with that outermost verb as the last item and add the list item `N`; if it is `-ćy`, continue adding list items; otherwise, build a list with the following argument as a whole as the last item. To make an argument whose outermost verb is `-ly` serve as a whole as the last item of the list, the final `ćy` must use `ću`. 

8.2.2. The action of `ćue...yuy` on the following argument can also have the aforementioned list-building feature, but that of `ćeu...yUy` does not. (`ćeu` can form a list in a different way.)

8.3.1. There are multiple ways to construct a list:
- `N1ćy N2ćy ... N_last ly` (expressing genitive semantics towards the following constituent) or `N1ćy N2ćy ... N_last (y)` (forming an argument of a higher-level heavy verb, or appearing at sentence end). 
- In the previous method, if `Nćy` is replaced with `NćueVyuy`, it means only the `N` but not `V` is affected by distribution. (e.g., `N1ćueV1yuy N2ćueV2yuy... N_last (l)y`.)
- `ćeu X1yeu X2yeu ... X_last yU(y) / yo` (`yU(y)` expresses verbal semantics towards the following constituent; `yo` indicates nominalisation of the whole without affecting percolation).

8.3.2. `lu/leu N1ćy N2ćy ... N_last yo` can package the entire list into a single noun so it can serve as a whole to form a genitive (without affecting percolation). To add `-u/e` to the list as a whole, one must form `leu N1ćy N2ćy ... N_last yu/ye`.

8.3.3. A list with the last element being empty (`N1ćy N2ćy ... N_last_occupied ćy ly`, `N1ćy N2ćy ... N_last_occupied ć(y) <end of higher-level argument>` or `ćeu X1yeu X2yeu ... X_last_occupied yeutyU(y) / yeutyo`) is called a strong list; otherwise, it is called a weak list.

8.4. Interaction between lists:
- When neither has been discharged, two contacting weak list phrases express a parallel relation (if their lengths differ, it indicates 'one item may correspond to multiple items', left to context; disallowed in strict grammar). 
- When neither has been discharged, if a strong list is the head of another list (strong or weak), they form a larger weak list via Cartesian product. 

8.5. The anti-list has two ways of construction:
- `N1ćy N2ćy ... N_last ćey`, which can zip a list. (the form of `ćey` corresponding to `ćue...yuy` is `ćue...yey`)
- `H ćye/yu Xye/yu ćye/yu ...`, which can unpack a list.

8.6. When an un-discharged list becomes an argument/genitive of an anti-list, zipping and unpacking are triggered, and the list structure ceases to exist. 

- When `N1ćueV1yuy N2ćueV2yuy... N_last (l)y` is discharged by `N01ćueV01yuy ćueV02yuy ... N0_last ćue V0_last yey`, it means `N01V01 ‘<branch of N1>,V1 N02V02 ‘<branch of N2>,V2 ... N0_last V_last <branch of N_last>`. When a term is `Nć(e)y` instead of `Nćue V yuy/yey`, its corresponding `V` is treated as `ly`. When the lengths differ, the shorter (anti-)list is seen to add `t` items at its end to compensate. `N1ćueV1yuy N2ćueV2yuy... N_last (l)y` can be discharged by solely `ćey` to mean `‘<branch of N1>,V1 ‘<branch of N2>,V2 ... <branch of N_last>`.

- In `H ćye/yu Xye/yu ćye/yu ...`, the placeholder symbol `ć` inside a `u/e` argument denotes 'filled by an item from "the list acting as the very last argument of `H`"'. If all remaining positions from a certain item onward are `ćyu/ćye`, one only needs to write a single `ćyu/ćye` as the last argument. The very last `yu/ye` of a `H` containing `ć` carries the responsibility of passing in the list to unpack, instead of filling the next trivial argument of `H`. (The actual number of arguments filled by list items is determined by the length of the list, hence `ćyu/ćye` as the last argument is not ambiguous; if the list is not long enough, redundant `ć`s are filled by `t`.)

*The 'list' mentioned in 8.4 and 8.6 includes lists returned after percolating upward distributively.*

8.7. Typically, the most common forms of anti-lists are `Nećyu/Nućyu`. If a `P_L` is terminated by `Nećyu/Nućyu`, that `P_L` is unpacked to become a series of arguments of that `Ne/Nu`.

8.8. `(leu) N1ćy N2ćy ... N_last yu/ye ćyu/ćye` and `N1ćy N2ćy ... N_last ly ćey...` are permitted, indicating the unpacking/elimination of a list followed by building a new list. (In this case, the list is not an argument/genitive of the anti-list, hence they are not reduced.)

8.9. `Nićuo` (written in brief form `Nćo`) denotes a `ćy`-list composed of multiple instances of the same name/kind.

---
### 9. Interrogatives

9.1. `his` and `hü` are interrogative percolators `P_Q`, whose discharger `D_Q` is the action of `z/g/f/?` on an absolutive. Something marked by `his` loses its `his` marker and participates in the semantics when it becomes an absolutive (not an ergative) of `z/g/f/?`.

9.2. `his/hü` is generally placed after the noun under discussion. If `his` is preceded by a noun, it means 'what `<noun>` / which `<noun>`' (querying an instance from the class represented by the preceding noun); if there is no preceding noun, it means 'what'.

9.3. `hü` emphasises that its preceding noun is the interrogative focus (the key point of determining if the expression is true or false). The situation where no noun precedes `hü` is also allowed. Multiple occurrences of `hü` on the same branch before discharge denote multiple foci in a single question.

9.4. Special (wh-) questions use `his`; polar (yes–no) questions often use `hü` (when discharged by `?`, `hü` can be omitted). Lists can be used to question multiple things simultaneously. For example, a selective question is a sentence that uses multiple `hü`s on multiple list branches.

9.5. `his` and `hü` can be discharged simultaneously. When both `his` and `hü` appear in the same list branch within the same `z/g/f/?` layer, it adds an interrogative focus on `hü`, but this expression still asks about `his`.

9.6. If `his` appears repeatedly in a special question or on the same list branch within the same `z/g/f/?` layer (or on different branches but discharged before the `z/g/f/?`), it refers to the same entity. To ask about different things simultaneously on the same list branch within the same `z/g/f/?` layer, use `hićis`, `hićas`, `hićos`. If `hićis/hićas/hićos` are used, `z/g/f/?` will return a list, or a list inside the original list.

9.7. If there are multiple nested layers of `z/g/f/?`, and a `his` belonging to an outer layer is placed inside an inner `z/g/f/?`, that `his` must become `lohis`. 

9.8. When a non-outermost `?` discharges a question (branch), it returns the question itself.

---
### 10. Restrictive Clauses

10.1. `his` forms restrictive clauses together with `z`, such as `zu ... his ... yo`. The absolutive of `z` is the condition to be satisfied, and the ergative of `z` is the class being restricted.

10.2.1. If `z` has multiple ergatives, the class it restricts is the union of those ergatives; if `z` has no ergative, the class it restricts is the universal set.

10.2.2. If `z` has multiple absolutives, it means finding a subset/instance for which the conjunction (AND) of those absolutives holds.

10.3.1. When a `z` discharges a question (branch) whose `F_Q` contains `his`, it returns:
- the subset of the noun preceding `his` (the intersection of the the nouns preceding `his` in different occurrences) and of the union of ergatives of `z`, or an instance of it, that can make the expression true; (as `z`'s return value often becomes an argument/genitive, hence it is usually an instance)
- `norzo`, (see 12.3), when the expression cannot be true whatever `his` takes.

10.3.2. If there is no `his` inside an absolutive of `z`, but `z` has an ergative or other absolutive(s) containing `his`, that absolutive is treated as having a `his` just after its final `y`. 

10.3.3. If there is no `his` inside any absolutive of `z`, and `z` has no ergative, `z` returns simply 'the expression itself'.

10.4. An ergative of `z` generally takes `Ni`, because restriction operates on a class, even though this `-i` is almost always omitted. A noun preceding `his` always represents a class and does not need an extra `hi`. 

10.5. `<empty genitive> + zućyu` denotes the conjunction (AND) of all list elements; `<empty genitive> + zećye` denotes the disjunction (OR) of all list elements. A `ćy`-list that remains undischarged at the end of a sentence defaults to 'and'.

10.6. Alternative ways of expressing unions and intersections: `N2 zu N1 his yo(hi)`; `ze Aye Bye Cyo(hi)`.

10.7. When restricting a pronoun, it is `mil/vil/rial/siol` that should be used as the ergative of `z`.

10.8. `lyl/lul + zu ...` and similar constructs can be used as lambda calculus.

---

10.9.1. If a phrase ending in `z` is placed directly before a noun, that `z`-phrase is considered a pre-modifier of the noun. `...his...z N` can be seen as `...his...ze N yo`. (Segmentation ambiguity also exists for the noun after `z`; in this case, `zey/ze` or `zly/zlu` can be used to indicate what is being restricted.) 

10.9.2. The construction `N1z N2` is allowed for modifying `N2`, where `N1` does not contain `his`. This usage is common when `N1` denotes 'something with ... property' rather than the fact of 'having ... property', and one wants to express 'an `N2` with ... property'. However, things that can already be expressed with `N1 N2` need not be written as `N1z N2`.

10.9.3. Special rule: in `H...hisyoz`, if `z` is followed by a noun, it can be written in brief form as `H...z` (omitting both `his` and the right parenthesis), as if `z` itself contained the right parenthesis in this case (structurally, `z` in this situation can be treated as `o`). Examples include configurations such as `u/e...yz`, `Nuz`, and `Nez`. In `Nu Xyz M`, the `his` corresponding to `M` serves as an argument of `X` itself, whereas in `Nu Xyuz M`, it serves as the next argument of `N`.

10.9.4. In `-z` pre-modifiers, one generally tries to use constituent inversion to form the pattern in 10.9.3 so as to avoid an explicit `his`.

10.11. `zu/zy his` (when directly adjacent) can be written in brief form as `zus/zys`.

---
### 11. Non-Restrictive Clauses, Affirmatives and Conditions

11.1. An affirmative percolator `P_A` can also be discharged by `z/g/f/?`. An absolutive of `z/g/f/?` containing an 
affirmative percolator is True only if both the overall expression and `P_A`'s subordinate clauses are True.

11.2. `gü` is a `P_A` and can denote an affirmative focus. It means the noun preceding it also affects the truthfulness of the whole clause.

11.3. `g/f` and `z` are syntactically identical, but semantically different. 
- `g` adds non-restrictive description of an instance. `g` clause discharges a `P_Q` but forms an affirmative percolator `P_A`; 
- `fu/fy` means 'when'. `z` denotes restriction of a class (finding an instance within a class), whereas `fu` finds a segment along an instance's worldline. 

11.4. If `g` has multiple absolutives, it asserts its ergative makes each those absolutives true. Multiple absolutives of `f`: `A fu B yu C yu D yo E` means 'if `A` satisfies 'if (if `B`, then `C`), then `D`', then `AE` holds'. `f/g` may also lack an ergative but cannot have more than one ergative.

11.5. `f/g` does not affect the noun class and returns its original ergative with time modification or affirmative percolator.

11.6. Most of the time, `f` and `g` take an instance as their ergative. `f` and `g` may also take `Ni` as their ergative, but this means a time modification or a description on each instance of the class, and has no effect on restricting the class.

11.7. For absolutive of `g` without `his`, it is treated similarly as `z`. If there is no `his` inside `fu ... yo`, it symply means the ergative of `f` does not correspond to a constituent in `fu ... yo`. (the ergative only gives a worldline to select from)

11.8. Specially, `<empty genitive> fu ... yo N` is seen as having the same semantics as `N fu ... yo`. Hence, equivalent forms include `N fu...yo ...`, `fu...yo N...`, or even `fu..., N...`. 

11.9. `safu/safy` means 'if' (condition in the future), while `vafu/vafy` means conditions in the past. `vafu/vafy + <future tense>`, `safu/safy + <past tense>`, and `rafu/rafy + <any>` can denote subjunctive mood. (Notably, the head of `safu...o` do not have to add extra `say/sao`; same for `vafu`.)

11.10. `Nofo` can also mean `when N`, where `N` does not have to include a `his`.

11.11. Similar to `zus/zys`, `fu/gu his` can be written in brief form as `fus/gus`. Their `y`-versions work analogously: `fys/gys`. 

---
### 12. Negation

12.1. `noy/nou ...` can express negation of an argument.

12.2. `nou/noy` originates from the ablative. `nou A yu B` means '`A` in not true, but `B` is true'.

12.3. `norzo` means 'None'. When it becomes an argument/genitive, it means the argument/genitive is filled by 'non-existential things'.

12.4. Essentially, both `hin` and `noy/nou` output the negation of something as a single 'true' whole. `norzo` is a negation of an 'argumental place'.

12.5. A stronger negation method is `nü`. `nü` is the negation percolator `P_N`, attached after `N` or `Ni`, whose discharger is a discharger of `P_A` and `P_L` at the same time, such as `zućyu/zećye/gućyu/gećye`. 

12.6.1 `nü` turns the entire sentence branch (an item in a `ćy`-list) negative, and emphasises that the preceding noun is the focus of negation (meaning the source of negation most likely lies there, though not guaranteed). The situation where no noun precedes `nü` is also allowed. Multiple occurrences of `nü` on the same branch before discharge denote a single negation with multiple foci.

12.6.2. Different types of `nü` negation:
- `Nnü` means this instance `N` makes the expression false and a different instance (can be of the same class) may make the expression true;
- `Ninü` means every instance of the class `N` makes the expression false and an instance of a different class may make the expression true;
- `Nnühi` means `N` as a class filling a genitive/argument makes the expression false and a different class may make the expression true;

12.7. Expressions like 'merely' and 'only' contain not only an affirmative component, but also the negation of other things. In this language, an affirmative word cannot negate the existence of other things, so this negation must be indicated explicitly. The full form for '`N1` as the only `N2`' is `N1 lu loćy lohini N2inü yo` (structure: `lu...yo` acts on the entire `ćy`-list structure; one branch of this list is the placeholder `lo`, and the other is `hini+nü` ('no non-...')). It is almost always written in brief form as `N1 ćinin N2`. `N1 ćinin` with `N2` omitted can mean 'only `N1`'.

12.8. The effect of `nü` penetrates through `noy/nou`. `noy A ly B nü` means 'It is false that `A` did not do `B`, and what `A` did not do is most likely non-`B`'.

12.9. When an expression with `hin/noy/nou` negation or discharged `nü` is the argument of another nagation word, the expression as a whole is negated. It can hence construct double negation.

---
### 13. Truthfulness

13.1. `vēriu noriyo(hi)` is the class of 'True/False'. `vēr/nor` means 'status of being a true/false thing'. 

13.2. A statement (a whole sentence that is not an argument of any word or `?`, or the whole clause enclosed by `‘‘...,,`) is seen as having a default outermost head: `<EVENT CHECKER>`. `<EVENT CHECKER>` is a discharger of any perlocator. 

13.3. When a speaker says a whole statement, they assert their whole sentence and all `g` clauses (not yet discharged) inside it are true. `<EVENT CHECKER>` acting on a statement returns `vēr`/`nor` based on whether the listener thinks the statement (along with all its `g` clauses) is true.

13.4.1. When an outermost `?` discharges a question (branch) whose `F_Q` does not contain `his`, it returns:
- `vēr/<the noun preceding hü>`, if the expression is True;
- `nor`, if the expression is False;

13.4.2. When an outermost `?` discharges a question (branch) whose `F_Q` contains `his`, it returns the same way `z` does.

13.5.`?/<EVENT CHECKER>` also discharges `nü`. Hence, the return value of a sentence with a `nü` not discharged by any word depeneds on the truthfulness of the whole expression after the `nü` has been discharged. Though `<EVENT CHECKER>` discharges `P_L` and `P_Q`, it still returns a list when there are multiple questions.

13.6. Finding a return value of `z/f/?/<EVENT CHECKER>` is a duty of the listener.

13.7. 'Answering a question' or 'judging a statement' is the action the listener expresses the return value of the sentence they have listened. Such return value is refered to as the first `ro` in their response. Hence they can answer by `(ro lyl) vēri/nori/...`. (Specially, for a selective question, they only have to answer `<the noun preceding hü>` for branches that are true.)

13.8. Expression with quantifiers: `zućyu Nimćo ...` means 'for every `N`, ...', while `zećye Nimćo ...` means 'for at leat one `N`, ...'.


---
## OTHER SEMANTICS

### 14. Notes to the Previous Sections

14.1. Pronouns can actually also be understood as percolators that 'discharge at certain specific heads' – for example, personal pronouns discharging at verbs capable of expressing reported speech, `vi` discharging at an exclamation mark, and so on. However, there is generally no need to make it that complicated.

14.2. Pseudo-left-associativity:
- Only in light-verb forms (including those formed from `Hy` but with no `-eu` in `H`) can a special verb perform the pseudo-left-associativity function on following arguments.    
- When the next verb is a heavy verb, note that the outermost verb is not necessarily the leftmost verb. For example, in `ly N1lu...o N2y`, `ly` still acts on `N1lu...o N2y` as a whole.    
- For a chain of `Nl/ć` light verbs where each verb except the first is eligible to form pseudo-left-associativity with its preceding verb, it follows complete inter-verb left-associativity. For example, `N0ly N1ćy N2ly N3ly V_ordinary` means '((V) of (N3 of (N1 and N2))) of N0'.     
- What follows `ćeu ... yuy` and `leu ... yuy` are arguments that the appositive verb needs to act upon, rather than serving to build lists and genitive sequences the way `ćy` and `ly` do.

---
### 15. Common Expressions

15.1.1. Expressing comparisons: `by/bu` means 'exceed in degree'. Comparative sentences commonly use list expressions such as `bećyu Xy ... ćy ...`, `bećyu ... ćy ... ly X`, or `ćey Xy ... ćuebyu ...` to compare `X`. 
- Comparing an instance with an instance is equivalent to the comparative. 
- Comparing an instance with a class indicates that the instance exceeds in degree all instances in that class other than itself;
- if this instance belongs to the latter class, the expression is equivalent to the superlative (however, forming this sentence does not automatically imply that the instance belongs to that class, which differs from ordinary languages). 

15.1.2. `b` can also have no specified object for comparison: `buo` means 'more ...', `beo` means 'less ...'.

15.2. Connections between clauses are usually realised by `g...`:
- `gys-cey` means 'because';
- `gys-cy` means 'therefore';
- `gys-nävisoy` means 'but';
- `gys-pacoy` means 'although'.

15.3. `ve ... yu ...` can express the meaning 'give'.

15.4. `N + ś + y/u` can transitivise a noun. For example, `mor` means 'mouth', and `morśy` means 'eat'. Notably, if one wish invert `Nś`'s arguments, speical constructs such as `l...eu NśyU` and `śU NyU/yo` must be used. (e.g. `śey mory` or `leu morśye` means `be eaten by`)

15.5. Some other basic vocabulary:
- `c` means 'cause / prompt';
- `p` means 'force / compel';
- `kon` means 'common / together', and `kony/konu` means 'and / with' in the sense of 'together'.
- `vl` is the root meaning 'want / desire', forming e.g. `vly/vlo`, etc. 
- `śuy/śeo/śeo-u` means `should`.

15.6. When `N mo` and `N co` form an ergative, they can express a putative or emphatic causative meaning.

15.7. `griqu ... yel ... (gri) ...` means `the more ..., the more ...`.

15.8. `Hz ...` usually means '... that is being `H`-en'; rather, `Htyulz ...` means '... that has been `H`-en' (resulted thing). But `Hz` is also used if it is not necessary to distinguish those meanings.

15.9. `tyli N` means something that is 'quasi-`N`' or will become `N`. `V tyli N` can has an approximate meaning to `H_V tyuyli N`. 

15.10. Considering 4.6, though `nou/vy/ry/sy/bay... <topic> <predicate>` and `<topic> vyl/ryl/syl/bayl... <predicate>` are rigorous forms, one may use `<topic> nou/vy/ry/sy/bay... <predicate>` in casual speech, where an optional `lo` in the predicate can roughly refer to the original topic.

15.11. Adverbial clauses can use `...yue...`, `...yely...`, `...yozus...`, `...yofus...`, `<certain prepositional roots>+u...yu`, `yel...yul...`, and so on. 

15.12. *The North Wind and the Sun*:

    Vay Nortven konu Soryo ryl räsɜmy ? vilhis pom buo.     
    Ro tamo ky kälz vēs tɜkuz vakzɜ var.      
    Siolir föty – śuy dixy vilzus frimo cy vakzɜ roy lo vēsyo pom buo.      
    Ky Nortvenly säpomo vennuo.      
    Gys-nävisoy griqu sio ven pomyel vakzɜly majo śany lo vēs.      
    Nortven xy oato dētanoy lo pēt.      
    Posuo ky Sorly kälo lixuo.      
    Vakzɜly brev tamo dētɜkoy lo vēs.      
    Ro cy Nortven xy vērdixy bećyu Sorćy mily pom.

---
### 16. Glossary of Allowed Non-grammatical Omissions and Brief Forms

.


---
## LEXICON

### 17. Orthography and Syllable Rules

Letters allowed to appear in roots:

A Simple vowels: `a e i u(/u/) o(/ɒ/ /ə/)`  
Ä Complex vowels: `ä(/ai/) å(/au/) ē(/ei/) ü(/y/) ö(/œ/) ɜ(ɜ) ia io iu oa`  
L Liquids: `l r(/ɹ/) v(/v/, both a liquid and a fricative)`  
B Plosives: `b p d t g(/g/) k`  
S Fricatives: `s ś(/ʃ/) j(/ʒ/) x(/x/) h(/h/) f v(/v/, both a liquid and a fricative)`  
C Affricates: `c(/ts/) ć(/tʃ/)`  
N Nasals: `m n ʌ(ŋ)`  
Vowel separator: `q(ʔ)`

Letters generally disallowed in roots:  
`y (/ɨ/ /j/) z (/z/, /əz/)`

Letters reserved for loanwords: `pf/dz/dj/w`.

Root syllable structure (parentheses indicate optionality):  
`(L/B/S/C/m/n)+A/Ä+(n/m/r/v/p/t/k/s/j/x/ʌ)`, excluding the `ɜr` combination (allowed between syllables)
`(L/B/S/C/m/n)+A+l/r/n/m+p/t/k/s`, excluding the `np/mt/mk/ms` combinations (allowed between syllables)
`b/p/s/f/v+l+(A+(n/m/r/v/p/t/k/s/j/x/ʌ))`  
`b/p/f/g/k/ć/ś/+r+(A+(n/m/r/v/p/t/k/s/j/x/ʌ))`  
`g/k/s+v+(A+(n/m/r/v/p/t/k/s/j/x/ʌ))`  
`s+m/n+(A+(n/m/r/v/p/t/k/s/j/x/ʌ))`

*`r/v/m/n` are allowed to form syllable nuclei on their own.*  
*A small number of words in the root list may violate the rules above, but no further such words are allowed, except for loanwords.*

To prevent confusion with the particles `u/e`: if `u/e` is at the end of a root, it must be written as `uq/eq`. If `u/e` is separated from the end of a root by only one consonant letter and is followed by another vowel, that consonant letter must be doubled, including `q`.

When root vowels of two different syllables meet directly, they must be separated by `q`. But when `-ɜ` touches another vowel, it turns `-ɜr`.

There is also an entirely newly designed script in which each consonant letter relies on stroke-corner shapes to attach vowel markings and adjust pronunciation, stacked within the same syllable like Hangul.

---
### 18. Selected Basic Morphology (Incomplete)

18.1. `an` corresponds to the Latin root *in*, and `ēx` corresponds to the Latin root *ex*. These spatial roots can serve not only as prepositions, but also as prefixes, suffixes, and so on. In addition, `pēx` means 'explode / explosion' and `pan` means 'contract / shrink'; more words of this kind can be formed.

18.2. Some suffixes: 
- `-om` means 'a situation/state having this appearance/feeling'. 
- `-or` means 'a concrete thing' (often used to form concrete nouns); for example, many nouns end in `-zor`. Even when there is no need to emphasise an 'adverbial' or 'concrete thing', consonant-final roots sometimes take `-or` for ease of pronunciation, though it is not mandatory. 
- `-im(i)` denotes a 'any of ...', emphasising the instance can be chosen very broadly within the class.
- `-ir` denotes the plural (in this language, the plural has only a semantic function, as its syntactic function is replaced by lists; `-ir` is used only when emphasising plurality).
- `-iv` denotes 'repetition / tendency'. 
- `sē` after a root denotes 'the property of ...'. 
- `-ēn` means the 'elementary unit of ...', 
- `-oa` can denote 'the rough region where ... is located'. 
- `-ɜ` denotes 'a person associated with ...', often forming `-zɜ`.

18.3. Some prefixes:
- `sä-` denotes the extreme of a degree; for example, `smy` means 'be like / resemble', and `säsmy` means 'be identical to'.
- `nä- ...` means 'not sufficiently', 'unsuccessfully'.
- `dē-` means 'in reverse / anti-'. `dēNoy` can have a meaning of 'eliminating the result of `Ny`', often forming the antonym of `Ny`.
- `rē-` means 'repeated'.
- `rä-` means 'backwards'. 

---
### 19. Root List

(See attachment)
