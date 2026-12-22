# A Method for Tracing Re-Edited News Screenshots to Their Source Videos Based on Archive Text Anchors and Provenance Separation

Ziyue Tang^a^, Jianwei He^a,\*^, Xiaoling Pan^b^, Hao Yuan^c^

^a^ School of Information Engineering, Ganbei University of Science and Technology, Jiujiang 332005, China\
^b^ Xiuchuan County Converged Media Centre, Jiangxi Province, China\
^c^ Ganjiang Shiyun Intelligent Media Technology Co., Ltd., Nanchang 330038, China

\* Corresponding author. E-mail address: hejw@gbust.edu.cn (J. He).

**Teaching example: the authors, institutions, dataset and results in this paper are fictional.**

## Abstract

When an old local news clip is passed off as footage of a new event, the newsroom that made it must show where the footage comes from, often from nothing but a screenshot of the re-shared version. Such a screenshot is hard to trace. Its frame has been re-edited (mirrored, cropped, set into a vertical layout), so whole-image and border-based matching compare the wrong pixels. And its text is mixed: the station's captions, unreadable when mirrored, stand beside a headline naming another place, re-captions, stickers and the interface of an app. The proposed method rests on two observations. Indexing has already read every archive keyframe, so a screenshot line that matches an archive line proposes the scale, position and orientation of the frame, agreeing lines confirm it, and most added text has no counterpart. Once the frame is located, the provenance of each line follows from its position, so the added text is set aside and the picture compared over its visible part, masked alike on both sides. On replays of a generated county-level archive of 240 items, the method ranked the source item first for 0.678 of 1,152 re-edited screenshots, against 0.332 for border trimming with a mirror retry and 0.225 for the screenshot as it is, each in its strongest configuration. Its text led 20.0% of the searches to the town named in the claim, against 66.1% for all of the screenshot's text. On unedited screenshots it was worse than the baselines (0.771 against up to 0.896), and screenshots whose station text could not be matched remain its main source of error.

*Keywords:* Screenshot provenance; Video retrieval; Re-shared news; Misinformation; Scene text; Image registration; Copy detection; Converged media

## 1. Introduction

A recurring kind of local rumour in China needs no fabricated footage at all: a clip broadcast months or years earlier by a county station is cut from its context and re-posted as a report of something that has just happened, often in another place. In its review of the rumours of June 2025, published on 9 July, the Cyberspace Administration of China listed "grafting" (移花接木) first among the techniques that rumour-makers used to invent or exaggerate events [1], and the special campaign launched on 24 July named the practice of taking old social news, "cutting its head and tail and hiding key elements such as time, place and outcome" [2]. Grafting is not limited to broadcast footage: in November 2025, a video of a casino abroad was presented as showing a games hall in a district of Shenyang [3]. The China Internet Joint Rumor Refutation Platform alone published more than 17,000 refutations in 2025 [4]. A refutation of this kind of rumour has to show where the footage comes from: which item it was, when it was broadcast and what it actually reported. For local footage the authoritative source is the archive of the station that made it, typically one of the county-level converged media centres, which now publish through social platforms as well as their own channels [5]. This paper considers the case in which the evidence that reaches such a newsroom, from the cyberspace office, a reader or a reporter, is a screenshot of the re-shared clip, possibly forwarded through a chat, rather than the clip itself.

How such a screenshot is traced today shows where the difficulty lies. Fact-checkers extract keyframes and submit them to reverse image search; in one worked example, a video posted in February 2022 as a strike on a power plant in Luhansk turned out to show the Tianjin port explosion of 2015 [6]. Web search engines, however, index the web, not a broadcaster's archive, and the frames of a county programme are rarely indexed anywhere. Inside the archive the obvious tools are those of copy detection and of text search. Copy detection has been studied with queries edited by crops, flips, overlaid text and emoji, padding and screenshots [7, 8], and descriptors trained on such edits are robust to many of them [9, 10]. Yet a screenshot of a re-shared clip is more than an edited copy: as the organizers of the 2021 image similarity challenge observed, mobile screenshots often capture the original content in a small region of the image [7], and around that region the re-editor has put text of its own. Text search over the archive's subtitles and speech can find an item from a few words of its captions, but only if the query contains those words and not much else. Research on misinformation videos, finally, decides whether a post is false [11, 12] or whether an image fits its caption [13, 14]; it does not find the item a post was cut from, even though, as a recent survey notes, a video that is not manipulated but accompanied by false or misleading text is exactly a misinformation video [15].

These observations define the problem studied in this paper. Given a screenshot of a re-shared clip and the archive of the station that broadcast it, the task is to find the source item, the archived video from which the frame was taken, and the moment the screenshot shows. Two difficulties make it hard. The first concerns the picture: the frame has been re-edited before it was shared. It is mirrored, cropped or zoomed, set into a vertical layout above and below which there are bands or a blurred copy of itself, and the station logo is often cropped or covered. A global descriptor of the whole screenshot then describes mostly what the re-editor added, and border trimming fails where the frame has no straight border or is cut by the edge of the screenshot. The second concerns the text: the station's own captions stand next to, or under, text added later. There is a headline that names another place and time, there are re-captions, subtitles typed again by an automatic captioner over the original ones, stickers, the account name, counts and buttons of the app, and in a forwarded chat the messages of the group. The added text is often larger and more abundant than the station's captions, and the headline is written to point elsewhere; text search over all lines is pulled toward the items it names. In a mirrored frame, moreover, the station's captions cannot even be read, while the added text, drawn after mirroring, can. The problem, then, is to trace a re-edited screenshot to its source item and moment in a broadcaster's archive when the geometry of the frame is unknown and the text in the screenshot is only partly the station's own.

The solution proposed here rests on two observations. First, the archive already knows what text the station put on screen and where: indexing has read every keyframe, so every subtitle, name strap, headline strip, logo and programme bug is on record with its box in frame coordinates. A line of the screenshot that matches an archive line ties the screenshot to the frame. The ratio of their sizes gives the scale, their positions give the offset, and whether the line can be read as it is or only in the mirror image gives the orientation. Lines that agree on the same transform confirm one another, and most text added after broadcast has no counterpart in the archive and cannot anchor the frame; the exceptions, chiefly re-captions that repeat a subtitle at another size, are discussed in Section 4.2. Second, once the frame is located, the provenance of every line follows from where it stands relative to the frame. Anchored lines are the station's, other text in the subtitle zone is a re-caption of the speech, and text outside the frame, interface text and text much larger than the station's subtitles were added. Only the first two are evidence about the source, and the picture can be compared with archive frames over the visible part of the frame only, with the same mask applied to both.

The study asks three questions. RQ1: Do archive text anchors recover the geometry of re-edited frames where border trimming fails? RQ2: Does separating the text by provenance keep the added claim from pulling the search toward other items without losing the station's own text? RQ3: How well does the method trace re-edited screenshots compared with searching the screenshot as it is and with border trimming, under each kind of re-editing, and where does it fail? The contributions are as follows.

(1) An archive-text anchoring of re-edited screenshots. Correspondences between the lines of a screenshot and the lines that indexing read in the archive give hypotheses of the similarity transform from frame to screenshot. Hypotheses are pooled by geometric consensus, and the mirror image is read only when no line anchors, so that mirrored, cropped and re-laid-out frames are registered without relying on borders or logos; when no line anchors at all, the method falls back to border trimming.
(2) Provenance separation and window-consistent matching. Each line is weighted in text search by a role that follows from its position relative to the registered frame, its size and its form, and the frame is compared with archive keyframes over its visible part, masked in the same way on both sides.
(3) An evaluation on replays of a generated county-level archive with a factorial set of re-editing operations modelled on the operation types named in regulators' notices and copy-detection benchmarks. It compares the method with the two obvious approaches in their strongest configurations, separates the contributions of its parts, analyses the failures and reports two designs that did not work.

Section 2 reviews related work. Section 3 analyses how old footage is re-shared, what a re-shared screenshot contains and where current search fails, and states the problem. Section 4 presents the method. Section 5 describes the experimental setup, Section 6 reports the results, Section 7 discusses them and their limitations, and Section 8 concludes.

## 2. Related work

### 2.1 Misinformation videos and out-of-context media

Chinese researchers have studied false news on short-video platforms closely. Qi et al. released FakeSV, with 1,827 fake, 1,827 real and 1,884 debunking news videos under 738 events from Douyin and Kuaishou, and detected fake news from the video, its title, its comments and the publisher [11]. Bu et al. surveyed misinformation videos and pointed out that nonmalicious editing blurs the line between forged and real videos, and that a real, unmanipulated video accompanied by false or misleading text is a misinformation video [15]; their FakingRecipe model describes fake news videos by how their materials are selected and edited [12]. Earlier work on Weibo fused the text, images and social context of posts to detect rumours [16], and adversarial training helped such detectors generalize to new events [17]. Out-of-context misinformation, where a real image illustrates a false event, has been modelled with synthetic image-caption mismatches [18] and detected with evidence gathered by inverse image search on the web [13] or with a multimodal large language model that explains its decision [14]. These methods answer whether a post is false or whether an image fits its caption; which item the footage comes from, and what it originally showed, is left to search.

### 2.2 Image and video copy detection

Copy detection asks whether a query is an edited copy of a reference. The 2021 image similarity challenge built its queries with crops, flips, overlaid text and emoji, screenshots and combinations of these [7]. SSCD learned a 512-dimensional descriptor robust to such edits by self-supervised training with strong augmentations [9], and D²LV, which ranked first of 1,103 participants in the matching track, added local verification of the matches to a learned descriptor [10]. For video, VCDB annotated more than 9,000 copied segment pairs among over 100,000 web videos [19], SVD collected over 500,000 short videos from Douyin for near-duplicate retrieval [20], VCSL and TransVCL addressed the localization of copied segments [21, 22], and the 2023 video similarity challenge carried such edits over to video and added others, such as stacking videos [8]; progressive learning of compatible features took second place in both of its tracks [23]. Copy detection treats overlaid text as noise; in a re-shared screenshot that noise is most of the image, and the station's own text is the most specific evidence it holds.

### 2.3 Partial duplicates, geometric verification and provenance

When a query contains only part of a reference, or the reference inside a larger image, partial-duplicate image search matches local features and checks their spatial layout; Zhou et al. encoded the relative positions of matched features to verify partial duplicates at web scale [24]. Such verification, like random sample consensus [25], keeps the matches that agree with a common geometry and discards the rest. Image provenance analysis goes further and reconstructs how a set of images was derived from one another [26]. The anchoring of this paper is a consensus over correspondences of a different kind: lines of text, which the archive has already located, instead of local image features.

### 2.4 Text in video

Lightweight OCR systems such as PP-OCR [27] and its successors [28], with text detectors such as DB [29], make it practical to read every keyframe of an archive on a CPU, and text read in video is a strong cue for retrieval when queries mention text that the video shows [30]. Speech can be captioned automatically with end-to-end recognizers such as Paraformer [31]; captions made this way repeat the speech of a clip, recognition errors included. Indexing text in video assumes that the query text belongs to the video. In a re-shared screenshot much of it does not.

### 2.5 Summary and research gap

Misinformation research decides whether a post is false but does not trace its footage; copy detection matches edited copies but treats the station's text as noise; partial-duplicate search and provenance analysis verify geometry with image features; and text-based video search trusts all the text of the query. To our knowledge, none of these methods uses the archive's own record of its on-screen text to locate a re-edited frame, and none separates the text of a query by where it came from. These two gaps are the subject of this paper: the first is closed by the archive text anchors of Section 4.2, the second by the provenance separation and window-consistent matching of Sections 4.3 and 4.4.

## 3. Problem investigation and formulation

### 3.1 How old footage is re-shared

The cases that reach a county newsroom follow a pattern that the regulator's notices describe in general terms. Footage of a real event is taken from an old item, "cut at its head and tail", and re-posted with the time, the place and the outcome hidden [2]; the new post presents it as news, sometimes from another place [1, 3]. On the way, the footage is re-edited. In a vertical post, a landscape frame is placed between bands, placed on an enlarged and blurred copy of itself, or zoomed until it fills more of the screen, which crops its sides. Re-uploaders also mirror the footage and cover or crop the station logo, edits of the kinds that copy-detection benchmarks include among their query transformations [7, 8]. A headline is written above the picture or across it, the speech may be captioned again by an automatic captioner over or above the original subtitles (a re-caption), and stickers are added. The case studied here is that of a screenshot of the post, with the app's interface on it, or of the chat in which it was forwarded.

### 3.2 What a re-shared screenshot contains

A re-shared screenshot therefore holds the source frame as one layer among several (Fig. 1, Table 1). The frame itself carries the station's own text: subtitles, name straps (captions that name a speaker), headline strips (a bar with the item's headline), the logo, the programme bug (the programme's name in a corner of the picture) and text in the scene such as signs and banners. Everything else was added after broadcast: the layout around the frame, the claim, the re-captions, the stickers, the interface of the app and, in a forwarded chat, the chat. Two properties of this composition matter for search: in a vertical layout the added layers occupy more of the screenshot, and carry more text, than the frame; and the claim names a place, an event and a time chosen to mislead, so it matches the archive's items about that place and kind of event.

![](figures/fig1_screenshots.png)

Fig. 1. Four re-edited screenshots from the test replays of Section 5, with the lines read by OCR outlined by the layer they were drawn on (ground truth of the replay, not the method's decision): green, the station's own text; orange, re-captions; red, text added by the re-editor (claims, stickers, app interface, chat). (a) Letterbox layout with the logo cropped; (b) blurred fill, mirrored, so that the station's text cannot be read; (c) zoomed crop with a re-caption over the subtitle; (d) forwarded in a group chat.

Table 1. Layers of a re-shared screenshot and what they do to whole-screenshot search.

| Layer | Added by | Text it carries | Effect on search over the whole screenshot |
|:--|:--|:--|:--|
| Source frame | station | subtitles, name straps, headline strips, logo, bug, scene text | the only evidence; often under half of the image |
| Layout (bands, blurred fill, zoom) | re-editor | none | descriptor dominated by the layout; no straight border for trimming (fill, zoom) |
| Mirroring | re-editor | station text unreadable | text of the frame lost; picture mirrored |
| Logo cropped or covered | re-editor | logo and bug lost | anchor of the station's identity removed |
| Claim headline | re-editor | another place, event and time | text search pulled to items of the claimed place |
| Re-captions | re-editor (automatic captioner) | speech with recognition errors, over the subtitles | station subtitles covered; the re-captioned speech still informative |
| Stickers | re-editor | short exclamations, place names | large text on the picture |
| App interface, chat | platform, forwarder | account names, counts, buttons, messages | many lines with no relation to the source |

### 3.3 Where current search fails

An analysis of the two obvious approaches on the development archive of Section 5 shows where current search fails. Searching the screenshot as it is (whole-image descriptor and all recognized lines as query text) ranked the source item first for 0.188 of the re-edited screenshots with its text alone, its best configuration (Section 5.3), and trimming the screenshot to the picture inside its detected border, with a retry on the mirror image, for 0.342 with its channels fused by query-adaptive weights, its best, although with fused channels both found every clean screenshot of the player (1.000 and 1.000). The failures had the two causes named in Section 1. Border detection located the frame correctly in only 7.9% of the re-edited screenshots, and in none of those with a blurred fill or a zoomed crop. And the added text misled the text search: for 66.2% of the screenshots, the item ranked first by the text of the whole screenshot came from the place named in the claim, although such items make up only 8.1% of the archive. In mirrored frames, the OCR of the screenshot as it is read almost no line of the station's own text that matched an archive line (0.00 on average), against 1.55 in the mirror image.

### 3.4 Problem formulation

The archive holds items $v$, each a video with keyframes $k$ at times $t_k$ (every 2 s). Indexing has read every keyframe: OCR line $\ell$ of keyframe $k$ has a text $a_\ell$ and a box $B_\ell = (x_0, y_0, x_1, y_1)$ in frame coordinates of the $640 \times 360$ proxy, and speech recognition gives a time-stamped transcript. A query is a screenshot $S$ of width $W$ whose OCR lines $q_j$ have a text $u_j$, a box $Q_j$ and a confidence $c_j$. The source frame appears in $S$ under an unknown similarity transform with mirroring,

$$ T:\; (x, y) \mapsto (\sigma s x + t_x,\; s y + t_y), \qquad \sigma \in \{+1, -1\},\; s > 0, \tag{1}$$

possibly only in part, and each line $q_j$ is either the station's own text, visible through $T$, or text added after broadcast. The task is to return the source item $v^{*}$ and the time $t^{*}$ the screenshot shows, together with a provenance report that separates the station's text from the added text. Neither $T$ nor the provenance of the lines is known.

## 4. Method

### 4.1 Overview

Fig. 2 shows the method. The screenshot is read by OCR. Its lines are looked up among the lines that indexing read in the archive, and every match proposes a transform $T$; the transform supported by the most lines is taken (Section 4.2). If no line matches, the mirror image of the screenshot is read and looked up in the same way; if still nothing anchors, the method falls back to border trimming. With the frame located, the visible window and the provenance of every line follow (Section 4.3). The native lines and the re-captions search the archive's text, the masked frame searches its keyframes, and the candidates are compared again with the same mask (Section 4.4). Time-aligned fusion returns the item and the time, and the provenance report lists what the station showed and what was added (Section 4.5).

![](figures/fig2_framework.png)

Fig. 2. Overview of the method. (a) Lines of the screenshot are matched with the lines read by indexing; the transform supported by the most lines registers the frame, with a second reading of the mirror image when nothing matches. (b) The provenance of the lines and the visible window follow from the frame; the native text, the masked frame and a window-consistent re-ranking search the archive.

### 4.2 Archive text anchors

**Archive lines.** The lines read by indexing are normalized by removing spaces and punctuation, lines shorter than four characters are dropped, and identical lines at the same place (boxes within 4 pixels) are stored once with the items in which they occur. The logo occurs in every item and a programme's name in the corner of the picture (its bug) in many, while a subtitle usually occurs in one item.

**Line matching.** A screenshot line $u$ of at least four normalized characters is compared with the archive lines that share at least half of its character bigrams, and at least two. It matches an archive line $a$ when their normalized edit similarity $1 - \mathrm{Lev}(u, a)/\max(|u|, |a|)$ reaches $\theta_a = 0.8$, or when $u$ is a contiguous part of $a$ with at least five characters and at least half the length of $a$, with similarity $|u|/|a|$. The second case covers lines cut by the edge of the screenshot or partly covered. Of several archive lines matched at the same place (boxes that agree to within about 6 pixels, the match starting at the same character), only the most similar is kept, and among equally similar ones the line that occurs in fewer items.

**Transform from one correspondence.** Let $U(\cdot)$ count the width of a normalized string in characters, a Chinese character counting 1 and any other character 0.55, and let $o$ be the position of the match in $a$. The width per character of the archive line, $\omega = (x_1^B - x_0^B)/U(a)$, gives two estimates of the scale,

$$ s^{\mathrm{w}} = \frac{(x_1^Q - x_0^Q)/U(u)}{\omega}, \qquad s^{\mathrm{h}} = \frac{y_1^Q - y_0^Q}{y_1^B - y_0^B}, \qquad s = \begin{cases} s^{\mathrm{w}} & 0.8 < s^{\mathrm{w}}/s^{\mathrm{h}} < 1.25 \\ s^{\mathrm{h}} & \text{otherwise,} \end{cases} \tag{2}$$

of which the width-based one is preferred because the detector's box adds a larger and more variable margin to the height of a line than to its width. The part of the archive line that the screenshot line covers spans

$$ \xi_0 = x_0^B + \omega\, U(a_{<o}), \qquad \xi_1 = \xi_0 + \omega \min\bigl(U(u),\, U(a) - U(a_{<o})\bigr), \tag{3}$$

and the offsets align the centres of the two spans:

$$ t_x = \tfrac{1}{2}(x_0^Q + x_1^Q) - \tfrac{s}{2}(\xi_0 + \xi_1), \qquad t_y = \tfrac{1}{2}(y_0^Q + y_1^Q) - \tfrac{s}{2}(y_0^B + y_1^B). \tag{4}$$

For a line read in the mirror image, Eqs. (2)-(4) are applied in the mirror image and the result is mapped back, $\sigma = -1$ and $t_x \leftarrow W - t_x$. Listing 1 gives the computation.

```python
def correspondence(qbox, qtext, abox, atext, start):
    """Scale and offsets of the frame from one screenshot line matched to an
    archive line (Eqs. 2-4); boxes are (x0, y0, x1, y1), both texts are
    normalized, start = position of the match in atext."""
    ua, uq = units(atext), units(qtext)
    if ua <= 0 or uq <= 0 or abox[2] <= abox[0] or abox[3] <= abox[1]:
        return None
    per = (abox[2] - abox[0]) / ua                    # width per character
    s_w = (qbox[2] - qbox[0]) / uq / per
    s_h = (qbox[3] - qbox[1]) / (abox[3] - abox[1])
    s = s_w if 0.8 < s_w / s_h < 1.25 else s_h
    xi0 = abox[0] + per * units(atext[:start])
    xi1 = xi0 + per * min(uq, ua - units(atext[:start]))
    tx = (qbox[0] + qbox[2]) / 2 - s * (xi0 + xi1) / 2
    ty = (qbox[1] + qbox[3]) / 2 - s * (abox[1] + abox[3]) / 2
    return s, tx, ty


def units(text):
    return sum(1.0 if "\u4e00" <= ch <= "\u9fff" else 0.55 for ch in text)
```

Listing 1. Transform from one correspondence between a screenshot line and an archive line.

**Consensus.** Every match of every line gives a hypothesis $h$, a transform $(\sigma(h), s(h), t_x(h), t_y(h))$ with the similarity of its match. Hypotheses are taken in order of similarity, those of archive lines that occur in fewer items first among equals, and joined to the first cluster whose leading hypothesis $g$ agrees with them,

$$ |\ln s(h) - \ln s(g)| < \tau_s, \qquad |t_x(h) - t_x(g)| < \tau_p \cdot 640\, s(g), \qquad |t_y(h) - t_y(g)| < \tau_p \cdot 360\, s(g), \tag{5}$$

with $\tau_s = 0.08$ and $\tau_p = 0.03$, or start a new cluster. Clusters are ranked by the number of distinct lines that support them and then by the summed best similarity of those lines. The transform of the winning cluster averages the best hypothesis of each supporting line, weighted by its similarity, geometrically for the scale. Its lines are the anchors. Most text added by the re-editor has no counterpart in the archive and cannot form a cluster. The exceptions are re-captions, which repeat a subtitle and can match it but are drawn at another size, so that they support a transform of their own, and a few short interface lines, such as the clock of the phone's status bar, which can match a number read in some archive frame. Such a transform rests on a single line and wins only when no other cluster has more lines or, with as many, a higher summed similarity (Section 6.3).

**Mirror cascade.** The screenshot is read as it is first. Only if no cluster is found is its mirror image read and matched; the station's text in a mirrored frame becomes readable there, while text added after mirroring becomes unreadable. If the frame was anchored in the mirror image, the lines of both readings are combined, the mirror boxes mapped back: where both readings found a line at the same place (boxes overlapping by more than 40%), the more confident reading is kept, and anchor lines are always kept. The claim and the other text drawn after mirroring are thus read in the plain reading, the station's lines in the mirror image. When the frame rests on a single anchor, which may be a re-caption drawn after mirroring, both orientations are kept for the picture comparison of Section 4.4. Algorithm 1 summarizes the registration.

```
Algorithm 1  Archive-text registration of a screenshot
Input:  screenshot S (width W); archive lines A with boxes in frame coordinates;
        theta_a = 0.8, tau_s = 0.08, tau_p = 0.03
Output: transform T = (sigma, s, tx, ty), anchor lines, or none
 1  for reading in (S as it is, mirror image of S):
 2      L <- OCR(reading)
 3      H <- empty
 4      for each line q in L:
 5          for each archive line a in A matching q (similarity >= theta_a or part):
 6              (s, tx, ty) <- correspondence(q, a)                    # Eqs. 2-4
 7              if reading is the mirror image: sigma <- -1, tx <- W - tx
 8              else: sigma <- +1
 9              add (sigma, s, tx, ty, similarity, q) to H
10      clusters <- greedy grouping of H by agreement (Eq. 5), best first
11      if clusters is not empty:
12          C <- cluster with the most distinct lines (ties: summed similarity)
13          T <- similarity-weighted mean of the best hypothesis per line of C
14          if reading is the mirror image: merge both readings (anchors kept)
15          return T, lines of C, (both orientations if C has one line)
16  return none                                   # fall back to B-Trim
```

**Fallback.** When no line anchors in either reading, the method has no frame by which to separate the lines and returns the ranking of B-Trim (Section 5.3), which trims the screenshot at the borders it detects and retries with the mirror image.

### 4.3 Visible window and provenance of the lines

The visible window $R$ is the frame rectangle under $T$, clipped to the screenshot. Crops made before the layout are not detected; the window then includes a few rows of band or fill above the frame, most of which the logo zone of Section 4.4 masks. For a line $q_j$ with box centre $(\bar x_j, \bar y_j)$, let $(\hat x_j, \hat y_j) = T^{-1}(\bar x_j, \bar y_j)$ be its position in the frame and $\hat h_j = (y_1^Q - y_0^Q)/s$ its height in frame pixels. Its role and query weight are

$$ (\rho_j, w_j) = \begin{cases} (\text{native}, 1) & q_j \text{ is an anchor} \\ (\text{outside}, 0) & (\bar x_j, \bar y_j) \notin R \\ (\text{interface}, 0) & u_j \text{ has the form of interface text} \\ (\text{re-caption}, w_r) & 296 \le \hat y_j \le 364,\; |\hat x_j - 320| < 160,\; \hat h_j \le 1.6\,h_{\max} \\ (\text{added}, 0) & \hat h_j > h_{\max} \\ (\text{other}, w_o) & \text{otherwise,} \end{cases} \tag{6}$$

tested in this order, with $w_r = 1$ and $w_o = 0.5$. The height limit $h_{\max} = 40$ pixels was set on the development archive somewhat above the recognized height of the station's subtitles and name straps; the station's own larger captions exceed it and are set aside with the added text (Section 6.4). Interface text is recognized by its form (Listing 2). The zone of the re-caption rule is the subtitle zone of the station's frame. A line there that is not an anchor is either a re-caption of the speech or a subtitle that indexing missed, and both are evidence about the speech; re-captions placed above the subtitles fall outside the zone and count as other text. "Other" lines inside the frame are scene text, smaller stickers or claims at caption size, and count half. Listing 2 implements Eq. (6).

```python
UI = re.compile(r"^(@|#)|^[\d.,]+[wW\u4e07]?$|^\d{1,2}:\d{2}|5G")
BUTTONS = {"\u5206\u4eab", "\u5173\u6ce8", "\u63a8\u8350",   # share, follow, feed
           "\u540c\u57ce", "\u8bc4\u8bba", "\u6536\u85cf"}   # nearby, comments, saved


def role(line, anchors, T, window, h_max=40.0):
    """Provenance role and query weight of one OCR line (Eq. 6);
    T = (sigma, s, tx, ty) as in Eq. 1, window = (x0, y0, x1, y1)."""
    i, text, (x0, y0, x1, y1) = line
    sigma, s, tx, ty = T
    cx, cy = (x0 + x1) / 2, (y0 + y1) / 2
    xn, yn = (cx - tx) / (sigma * s), (cy - ty) / s       # frame coordinates
    h = (y1 - y0) / s
    if i in anchors:
        return "native", 1.0
    if not (window[0] - 2 <= cx <= window[2] + 2
            and window[1] - 2 <= cy <= window[3] + 2):
        return "outside", 0.0
    t = text.replace(" ", "")
    if UI.search(t) or t in BUTTONS:
        return "interface", 0.0
    if 296 <= yn <= 364 and abs(xn - 320) < 160 and h <= 1.6 * h_max:
        return "re-caption", 1.0
    if h > h_max:
        return "added", 0.0
    return "other", 0.5
```

Listing 2. Provenance role of a line relative to the registered frame.

### 4.4 Text search and window-consistent matching

**Text.** The archive's text is indexed per segment of 10 s, taken every 5 s: the lines read in its keyframes, linked across keyframes into tracks, and the speech recognized in it, as character bigrams weighted by BM25 [32]. The query text is the sum of the lines with weight $w_j c_j$, so the claim, the interface and the chat contribute nothing unless they lie inside the frame at caption size, and the station's lines contribute fully.

**Picture.** The screenshot is warped back into frame coordinates by $T^{-1}$, which also undoes mirroring. Its validity mask $M$ keeps the visible window and removes the logo zone (the top 48 rows of the frame), the boxes of the interface, added and re-caption lines inside the window, padded by a quarter of their height, and the bottom 60 rows when a line in the subtitle zone is taken for a re-caption; other lines are not masked. The logo zone is removed because the logo and the bug are the same in every item and are the parts re-editors crop or cover. Masked pixels are filled with the mean colour of the valid ones, and the result is described like the keyframes of the archive, by the feature map $f(\cdot)$ of a ResNet-34 [33] at $320 \times 180$, generalized-mean pooling [34] and the PCA whitening $\Pi$ to 256 dimensions,

$$ d_T = \Pi\bigl(\mathrm{GeM}(f(\mathrm{fill}(S \circ T, M_T)))\bigr), \tag{7}$$

where $S \circ T$ denotes the screenshot warped into frame coordinates and $M_T$ its mask. Fig. 3 shows the steps for a mirrored screenshot.

![](figures/fig3_anchoring.png)

Fig. 3. Registration of a mirrored screenshot with a blurred fill. (a) The screenshot with its anchor lines (green), read in the mirror image, and the frame they locate (dashed); the claim and the app's lines play no part. (b) The native view: the screenshot warped back into frame coordinates and un-mirrored, with the logo zone and the interface line inside the frame masked (light). (c) The archive keyframe of the source item nearest in time, under the same mask.

**Window-consistent re-ranking.** The archive keyframes were described whole, while the query shows only the window; comparing the two penalizes every candidate for the parts the query lacks. The candidates of the visual search (the $K_v = 24$ most similar keyframes) and of the text search (the keyframes of the best segment of each of the $K_t = 4$ best items, extended by 2 s) are therefore described again with the query's own mask and fill,

$$ r(k) = \max_{T' \in \mathcal{T}} \bigl\langle d_{T'},\, \Pi\bigl(\mathrm{GeM}(f(\mathrm{fill}(k, M_{T'})))\bigr)\bigr\rangle, \tag{8}$$

where $\mathcal{T}$ holds $T$, and its mirror when the frame rests on a single anchor. After re-ranking, the visual channel consists of these candidates with the scores $r(k)$; the other visual candidates are dropped, and keyframes proposed by the text search enter the visual channel even when the picture search did not rank them.

### 4.5 Fusion and the provenance report

The two channels are fused with time alignment: each channel's scores are divided by its best score, and an item's score at time $t$ sums, with equal weights, the best score of each channel within $\Delta = 6$ s of $t$,

$$ F(v, t) = \tfrac{1}{2} \sum_{c \in \{\text{text}, \text{picture}\}} \max_{(v, t_0, t_1, z) \in \mathcal{K}_c,\; t_0 - \Delta \le t \le t_1 + \Delta} \frac{z}{\hat z_c}, \tag{9}$$

where $\mathcal{K}_c$ is the candidate list of channel $c$ and $\hat z_c$ its best score, a text candidate covers a segment $[t_0, t_1]$ and a picture candidate a keyframe time $t_0 = t_1$. $F$ is evaluated at the candidates' times (keyframe times and segment midpoints), items are ranked by their best score, and the time at which it is reached is the reported time; when one channel is empty, the other decides alone. With the item, the method reports what a refutation needs: the native lines as the station broadcast them, the claim and the other added lines, and the transform, which shows how the frame was mirrored, cropped and placed. When no line anchors the frame, the method returns B-Trim's item and time without a report or a transform.

## 5. Experimental setup

### 5.1 Archive

The experiments use replays of a generated archive of a county-level converged media centre: items whose content, text and timing are known exactly, rendered and then processed by the same programs that would process real footage. A generator writes six kinds of programmes of a fictional county (news, rural affairs, meetings, tourism, replays of live-commerce streams and policy explainers) as Chinese scripts with speakers, places, people, firms and figures. It renders them at $640 \times 360$ with the station's broadcast graphics: the logo, the programme bug, subtitles of at most 16 characters, name straps, headline strips, tourism captions, live-stream stickers and slides, and text in the scene such as shop signs and banners. Every item is stored as a JPEG proxy. The test archive holds 240 items (4.4 h), the development archive 120 other items of the same kinds. Indexing samples a keyframe every 2 s (7,895 keyframes in the test archive), reads it with the tiny PP-OCRv6 models of PaddleOCR 3.7 [35], successors of the PP-OCRv5 models of PaddleOCR 3.0 [28], and describes it as in Section 4.4. It also indexes the transcript of a simulated speech recognizer. Its base character error rate is 2.5% to 10% depending on the kind of speaker, varies between items by a log-normal factor for the recording conditions ($\sigma = 0.3$) and is three times as high on names; 75% of its errors are substitutions, most of them by characters with the same pinyin, 15% deletions and 10% insertions. Meetings and live-commerce replays carry no subtitles, and a tourism item carries them with probability 0.6. In all, the test archive holds 7,856 distinct archive lines of at least four characters.

### 5.2 Re-edited screenshots

Each query is a screenshot of one frame, at a random time of a random item, re-edited by the operations of Section 3.1 (Table 2). Their parameters and shares are the authors' choices. Four operations are crossed in a factorial design. The layout is a letterbox between black, dark or white bands, a blurred and enlarged copy of the frame as background, or a zoomed crop that keeps 55% to 75% of the frame's width, at a random offset, on bands or a blurred fill, and in 40% of cases without up to 30 rows at its top. The frame is mirrored or not, the subtitles are re-captioned or not, and the result is forwarded as a chat screenshot or not. Every one of the 24 cells holds 48 test screenshots (1,152 in all) and ten development screenshots. The other operations vary at random within each cell, with the shares of Table 2. Every re-edited screenshot carries a claim of one or two lines of 50 to 66 pixels, above the frame or across its top, that names another town of the county, an event of the kinds that local rumours report, such as a flash flood or a factory fire, and often a time. The re-captions show the sentence being spoken at that moment, passed through the same simulated recognizer as the archive's speech, as a window of 8 to 14 characters at 1.25 to 1.7 times the size of the station's subtitles (at most 64 pixels), in one of four styles: on a dark bar or a bubble over the subtitles, outlined over them, or above them. A re-caption is drawn only when someone speaks at that moment, so the re-captioned half of the design includes screenshots without one, and it covers a subtitle only where the item has subtitles (Section 6.2). The added text uses the open fonts Douyin Sans, ZCOOL QingKe HuangYou and ZCOOL KuaiLe and, for 20% of the claims and 30% of the re-captions, Microsoft YaHei Bold, the station's own font. As a control, 96 test screenshots (24 development screenshots) show the player without any re-editing, each enlarged to $960 \times 540$ with probability 0.5 and shown with its progress bar with probability 0.5 (56 and 35 of the test screenshots). The re-edited screenshots are compressed as JPEG (quality 78 to 91), the clean ones at 84 to 92; chat screenshots are compressed again as a thumbnail (70 to 84) and as a whole (75 to 87).

Table 2. Re-editing operations of the query set.

| Operation | Realization in the replays | Share |
|:--|:--|:--|
| Layout | letterbox; blurred fill; zoomed crop (55%-75% of the width) | 1/3 each (factor) |
| Mirroring | horizontal flip of the frame before layout | 1/2 (factor) |
| Re-captions | recognized speech over or above the subtitles, 4 styles, 3 fonts; drawn only while someone speaks | 1/2 (factor) |
| Chat forwarding | screenshot shrunk to 50%-66% in a group chat with messages about the claim | 1/2 (factor) |
| Logo | kept, pixelated or cropped with the top of the frame (letterbox and blurred fill); cut wholly or in part (zoomed crop) | 2/9 each; 1/3 |
| Claim | 1-2 lines naming another town, an event and often a time | all |
| Line below the frame | an appeal to viewers or topic tags, where there is room | 70% |
| Sticker | an exclamation or a place name on the picture | 50% |
| App interface | status bar, tabs, buttons, counts, account, caption with topics | 85% |
| Colour tint | saturation, brightness and colour balance changed | 30% |

### 5.3 Baselines

The method is compared with the two obvious ways of searching an archive with a screenshot. B-Shot searches with the screenshot as it is: the descriptor of the whole image and all lines read in it as query text. B-Trim trims the screenshot to the picture inside it and retries with mirror images. Its border detection keeps up to two picture-like quadrilaterals (convex, with an aspect ratio between 1.3 and 2.3 and not mostly blank), and its visual score is the best similarity of the whole image, its mirror, the detected pictures and their mirrors. As text it takes the lines of both readings, as is and mirrored, keeping at each place the more confident reading, with the lines outside the first detected picture at half weight, or all lines at full weight when no picture is detected. Both baselines use the archive index and the time-aligned fusion of the method, so that the differences come from how the screenshot is read and matched rather than from the index. Each baseline is evaluated in four configurations: its picture alone, its text alone, both channels fused with the equal weights of Eq. (9), and both fused with query-adaptive weights. The latter is a simplified form of the late fusion of Zheng et al. [36], in which each channel is weighted by one minus the mean of its normalized scores at ranks 2 to 10, so that a channel whose best item stands out counts more. On the re-edited development screenshots, the best configuration was the text alone for B-Shot (0.188) and adaptive fusion for B-Trim (0.342, against 0.312 for its text alone); on the re-edited test screenshots it was the text alone for both. The comparisons of Section 6 take each baseline in its best configuration on the test screenshots compared, the text alone for re-edited screenshots and fused channels for clean ones, a choice that, if anything, favours the baselines.

### 5.4 Metrics

R@1 and R@10 give the share of screenshots whose source item is ranked first or among the first ten, and MRR the mean reciprocal rank, counted to rank 100. Loc counts a screenshot as located when the item ranked first is the source and its reported time lies within 5 s of the screenshot's time. Mis is the share of screenshots whose first-ranked item comes from the town named in the claim; by chance it would be 8.2%, the mean share of such items in the archive. Registration is correct when the orientation is right, the scale is within 8% ($|\ln(s/s^{*})| < 0.08$) and both offsets are within 5% of the frame's width and height; for a frame resting on a single anchor, for which both orientations are kept, either orientation counts. It is grossly wrong when it is not correct and the scale is off by more than 15% ($|\ln(s/s^{*})| > 0.15$) or no kept orientation is right. Border detection is judged by the same tolerances on its horizontal scale and offsets, in either orientation. For the provenance, each recognized line is labelled by the layer it was drawn on, from the ground truth of the replay: a line whose centre lies in the box of an added item, with a margin of 6 pixels, takes that item's kind, so that a station line under a sticker or a claim counts as added. The share of lines kept (weight above zero) is reported for each kind. Intervals are 95% bootstrap intervals (2,000 resamples) in which the screenshots of one source item are resampled together, since the 1,152 re-edited screenshots come from 237 items, up to 13 from one item; differences between methods are paired.

### 5.5 Implementation

All parts run on a CPU. OCR is RapidOCR 3.10.1 [37] with the PyTorch engine and the PP-OCRv6 models of PaddleOCR 3.7 [35], which continue the PP-OCR line [27, 28], the small models for screenshots (shorter side scaled up to at least 736 pixels) and the tiny models for archive keyframes; the descriptor is a frozen ImageNet ResNet-34 with GeM pooling ($p = 3$) whose PCA whitening was fitted on the development archive. The thresholds of the registration and the constants of the provenance rules were set on the development archive. The fusion (equal weights, $\Delta = 6$ s), the weight $w_o = 0.5$ and the numbers of candidates $K_v$ and $K_t$ were fixed in advance and kept, although on the development set some alternatives did slightly better (Section 6.7). Two changes were made after the first test run, both prompted by reviews of the paper and the code, and all results were recomputed. The fallback, which had located the frame by border detection when no line anchored, was replaced by B-Trim's ranking. And the matching of archive lines, which had kept whichever of several matches at the same place it met first, in an order that depended on how strings were hashed, was made deterministic by keeping the most similar (Section 4.2); this changed the registration of 444 of the 1,152 re-edited test screenshots and raised the share of correct registrations from 52.9% to 55.0% on the development set (from 58.1% to 59.5% on the test set). The first test run had ranked the source item first for 0.672 of the re-edited screenshots (Mis 13.8%); with both changes the method reaches 0.678 (Mis 16.0%). For every screenshot the experiments read both images and apply the cascade's decision afterwards, which gives the same results as the cascade; times come from a separate run of the cascade (Section 6.8) and are single-thread CPU times, measured as process time on a machine shared with other jobs.

## 6. Results

### 6.1 Overall comparison

Table 3 compares the methods in all their configurations. On the re-edited screenshots, the proposed method ranked the source item first in a share of 0.678 (95% interval [0.641, 0.711]), against 0.332 for B-Trim and 0.225 for B-Shot, each with its text alone, its strongest configuration. The paired difference from B-Trim was 0.345 [0.311, 0.380]: the method found 432 source items that B-Trim missed and missed 34 that B-Trim found. It also located the moment within 5 s more often (Loc 0.598 against 0.286 and 0.187). On the clean screenshots of the player, however, the method was worse than the fused configurations of the baselines (R@1 0.771 against 0.896 for B-Shot with adaptive weights; paired difference -0.125 [-0.209, -0.042], with 14 losses and 2 wins). Part of the loss came from the registration: all 96 clean screenshots were anchored, but 7 of them wrongly, and of these the method found 0.286, against 0.809 of the others. The rest is a cost of how the method reads an unedited frame, in which every line is the station's and nothing needs to be masked. Its masked native view found 0.685 of the correctly registered screenshots, against 0.831 for the descriptor of the whole screenshot, most of all under the player's progress bar (0.514 against 0.714 for all 35 screenshots that show it), and weighting every line equally raised R@1 to 0.802. The masks of the added lines were not the cause (without them the method found 0.760), but the mask of the logo zone was part of it: without that mask the native view found 0.740 of the clean screenshots instead of 0.656, although the method as a whole gained less (0.781). The 24 clean screenshots of the development set showed this cost only weakly (0.917 against 1.000).

The channels show where the difference arises. The picture of the whole screenshot found almost nothing (R@1 0.007), because the frame is a small and often mirrored part of it; border trimming with mirror retries raised this to 0.069, and the masked native view of the registered frame to 0.404. The text did more in all three methods: text search over all lines of the screenshot reached 0.225, the two readings with the lines outside the detected picture at half weight 0.332, and the provenance-weighted lines of the registered frame 0.503. Fusing the two channels helped the method (0.678 against 0.503 for its text alone) but not the baselines, whose picture channels rank wrong items first. With equal weights such a channel counts as much as the text, and fused, B-Shot fell to 0.090 and B-Trim to 0.221. Query-adaptive weights limited the loss (0.150 and 0.303) without removing it, because the scores of B-Trim's picture at ranks 2 to 10 averaged 0.81 of its best, against 0.70 for its text, so that the picture still carried much of the weight.

Table 3. Tracing re-edited screenshots (n = 1,152) and clean screenshots of the player (n = 96) with each configuration of each method. R@1, R@10, MRR and Loc are shares or means over screenshots; Mis is the share whose first item comes from the town named in the claim (chance 8.2%). For the 237 re-edited screenshots without anchors, each row of the proposed method holds B-Trim's ranking in the same configuration.

| Method | Channels | R@1 | R@10 | MRR | Loc | Mis | R@1 clean |
|:---------|:-----------------------|------:|------:|------:|------:|------:|------:|
| B-Shot | picture | 0.007 | 0.069 | 0.031 | 0.004 | 8.4% | 0.823 |
| B-Shot | text | 0.225 | 0.500 | 0.322 | 0.187 | 66.1% | 0.562 |
| B-Shot | both, equal weights | 0.090 | 0.411 | 0.180 | 0.035 | 61.3% | 0.875 |
| B-Shot | both, adaptive weights | 0.150 | 0.446 | 0.245 | 0.089 | 56.3% | 0.896 |
| B-Trim | picture | 0.069 | 0.155 | 0.104 | 0.053 | 8.7% | 0.823 |
| B-Trim | text | 0.332 | 0.694 | 0.460 | 0.286 | 51.4% | 0.542 |
| B-Trim | both, equal weights | 0.221 | 0.581 | 0.321 | 0.130 | 48.0% | 0.875 |
| B-Trim | both, adaptive weights | 0.303 | 0.648 | 0.411 | 0.211 | 45.6% | 0.885 |
| Proposed | picture (registered frame) | 0.404 | 0.543 | 0.453 | 0.326 | 4.3% | 0.656 |
| Proposed | text | 0.503 | 0.799 | 0.605 | 0.420 | 20.0% | 0.552 |
| Proposed | both, equal weights | **0.678** | **0.812** | **0.727** | **0.598** | 16.0% | 0.771 |

### 6.2 Results by re-editing operation

Table 4 and Fig. 4 break the results down by operation. The method ranked the source item first more often than both baselines for every value of every operation. Its advantage over B-Trim was largest with a blurred fill, where border detection finds no frame (0.716 against 0.260); with a zoomed crop it was about as large as in the letterbox layout (0.602 against 0.294, and 0.716 against 0.443), because the zoom also cuts the logo and part of the station's text, so that fewer frames were anchored correctly (Table 5). Mirroring cost B-Shot most of what its text found (0.384 without, 0.066 with mirroring), since the station's text of a mirrored frame cannot be read as it is, but cost the method and B-Trim, which both read the mirror image, little (0.696 and 0.660; 0.358 and 0.307). Re-captions and the loss of the logo hurt the method most. With re-captions its R@1 fell from 0.776 to 0.580. Within the re-captioned half, it found 0.631 of the source items when a re-caption covered a subtitle (369 screenshots), 0.532 when it covered none, because the frame had no subtitle at that moment or the re-caption was drawn above it (154), and 0.358 in the 53 screenshots in which nobody spoke, so that the frame had neither subtitle nor re-caption. The re-captions themselves helped the text of B-Shot (0.177 without, 0.273 with them), since they repeat the speech. The more of the logo survived, the better the method did: 0.792 with the logo kept, 0.724 pixelated, 0.628 cropped away and 0.602 cut by the zoom. Forwarding in a chat lowered R@1 from 0.717 to 0.639 and the app interface from 0.729 to 0.669, while stickers (0.677 without, 0.679 with them) and the colour tint (0.673 and 0.689) hardly changed it.

![](figures/fig4_r1_by_operation.png)

Fig. 4. R@1 by re-editing operation on the re-edited test screenshots, with each baseline in its strongest configuration (text alone). Each group holds the screenshots with the given value of one of the four crossed operations; Table 4 gives all operations.

Table 4. R@1 by re-editing operation, with each baseline in its strongest configuration, the text alone. Each row holds the re-edited screenshots with the given value of one operation; the other operations vary as in Table 2.

| Operation | Value | n | B-Shot (text) | B-Trim (text) | Proposed |
|:--|:--|--:|--:|--:|--:|
| Layout | letterbox | 384 | 0.240 | 0.443 | 0.716 |
| | blurred fill | 384 | 0.216 | 0.260 | 0.716 |
| | zoomed crop | 384 | 0.219 | 0.294 | 0.602 |
| Mirroring | no | 576 | 0.384 | 0.358 | 0.696 |
| | yes | 576 | 0.066 | 0.307 | 0.660 |
| Re-captions | no | 576 | 0.177 | 0.337 | 0.776 |
| | yes | 576 | 0.273 | 0.328 | 0.580 |
| Chat forwarding | no | 576 | 0.293 | 0.434 | 0.717 |
| | yes | 576 | 0.156 | 0.231 | 0.639 |
| Logo | kept | 264 | 0.235 | 0.394 | 0.792 |
| | pixelated | 257 | 0.202 | 0.304 | 0.724 |
| | cropped | 247 | 0.247 | 0.356 | 0.628 |
| | cut by the zoom | 384 | 0.219 | 0.294 | 0.602 |
| Sticker | no | 561 | 0.234 | 0.323 | 0.677 |
| | yes | 591 | 0.217 | 0.342 | 0.679 |
| Colour tint | no | 786 | 0.230 | 0.345 | 0.673 |
| | yes | 366 | 0.213 | 0.306 | 0.689 |
| App interface | no | 166 | 0.380 | 0.470 | 0.729 |
| | yes | 986 | 0.199 | 0.309 | 0.669 |

### 6.3 Registration of the frame (RQ1)

Archive text anchors located the frame in 79.4% of the re-edited screenshots, and the frame they located was correct for 59.5% of all of them (Table 5). Border detection, on which B-Trim relies, was correct for 7.8%. It found frames in letterbox layouts (23.4%), where the frame has straight edges against the bands, but never with a blurred fill or a zoomed crop. The anchors were correct almost as often in mirrored frames as in frames that were not mirrored (57.1% against 61.8%), because the mirror reading made the station's text legible: in the mirrored screenshots it matched 1.59 lines of the station's text with an archive line on average, the plain reading 0.00. The mirror image had to be read for 89.2% of the mirrored screenshots and 20.5% of the others. In the remaining 62 mirrored screenshots, a line anchored in the plain reading (in 61 of them a re-caption, drawn after mirroring), and 6 of these frames were correct.

The number of agreeing lines decided the quality of a registration (Fig. 5). When two or more lines supported the transform, which happened in 44.3% of the registered screenshots, the frame was correct in 93.1% of them and grossly wrong in 1.5%. A single anchor line gave a correct frame in 60.4% of the cases and a grossly wrong one in 24.5%. Of the 202 single-line registrations that were wrong, 72 rested on a re-caption, 124 on a line of the station's own frame and 6 on other lines: 5 interface lines, four of them the clock of the status bar, and 1 station line that lay under a sticker and was labelled as one. The station's lines were the logo or a programme bug at the top of the frame (52), a subtitle (21) or another caption or scene text (51). A re-caption matches the archive line of the subtitle it repeats but is drawn at another size, and when no other line of the station survives, nothing outvotes the transform it proposes. With re-captions in the screenshot, the share of correct registrations fell from 78.8% to 40.1%. The logo helped where it survived. In the letterbox and blurred-fill layouts, where its treatment varies independently, 81.4% of the frames were correct with the logo kept, 61.5% with it pixelated and 49.4% with it cropped away; in the zoomed crops, which always cut it, 49.5%.

Table 5. Registration of the frame. Anchored: share of screenshots with a transform from archive text anchors; correct: orientation right, scale within 8% and offsets within 5% of the frame size (for a single anchor, either orientation; Section 5.4); border: correct registration by border detection. The re-captioned half includes the screenshots in which nobody spoke, so that no re-caption was drawn.

| Screenshots | n | Anchored | Correct (anchors) | Correct (border) |
|:--|--:|--:|--:|--:|
| Letterbox | 384 | 84.6% | 63.0% | 23.4% |
| Blurred fill | 384 | 82.6% | 65.9% | 0.0% |
| Zoomed crop | 384 | 71.1% | 49.5% | 0.0% |
| Not mirrored | 576 | 79.7% | 61.8% | 6.8% |
| Mirrored | 576 | 79.2% | 57.1% | 8.9% |
| Re-captioned half | 576 | 70.1% | 40.1% | 6.2% |
| Forwarded in chat | 576 | 78.5% | 55.6% | 3.6% |
| All re-edited | 1,152 | 79.4% | 59.5% | 7.8% |

![](figures/fig5_registration.png)

Fig. 5. Registration of the frame on the re-edited test screenshots. (a) Share of screenshots with a frame from archive text anchors (light), with a correct frame from the anchors (dark) and with a correct frame from border detection (orange), by re-editing operation. (b) Scale of the anchored frame relative to the true scale on a log2 scale, for frames supported by two or more lines and by a single line; dotted lines mark ±8%.

No line anchored the frame in 237 screenshots (20.6%), for which the method returns the ranking of B-Trim. Of these, 46.8% were zoomed crops, 97.9% had lost their logo by cropping, cutting or pixelation, and 62.0% had a re-caption. The frame had a subtitle of the station at that moment in 40.1% of them, and in 92 of these 95 screenshots a re-caption covered it.

### 6.4 Provenance of the text and misdirection (RQ2)

In the 915 screenshots in which the frame was anchored, the provenance rules kept 95.3% of the station's own lines and 85.9% of the re-captions as query text, and set aside 94.4% of the claim lines, 92.2% of the stickers, 96.4% of the lines below the frame, 99.6% of the interface lines and 99.9% of the chat lines (Table 6, Fig. 6(a)). Of the station's lines, 68.3% were kept as anchors, 25.2% with half weight as other text and 1.8% by the re-caption rule; of the re-captions, 51.0% were kept by the re-caption rule, 12.6% with half weight and 22.3% because they had been taken as anchors, most of them in wrongly registered frames (73 of 85). Of the 95 claim lines that were kept, 82 came from zoomed crops, where the claim is drawn over the picture at a size that the zoom brings within the range of the station's captions; 93 of them counted as other text inside the frame, with half weight, and 2 were anchors, station text that lay under the box of the claim and was therefore labelled as claim (Section 5.4). Of the 104 lines of the station that were set aside, 62 fell outside a wrongly registered frame, 40 were captions taller than $h_{\max}$, 15 of them in news items, 10 in policy explainers and 15 in live-commerce replays, and 2 had the form of interface text.

Table 6. Provenance of the recognized lines of the re-edited screenshots in which the frame was anchored (n = 915), by the layer a line was drawn on: share kept as anchors, by the re-caption rule (weight 1), as other text (weight 0.5) and in all. The station's own text includes scene text; labels follow the boxes of the replay (Section 5.4).

| Layer of the line | Lines | Anchors | Re-caption (1) | Other (0.5) | Kept |
|:---------------------------|-------:|-------:|-------:|-------:|-------:|
| Station's own text | 2,227 | 68.3% | 1.8% | 25.2% | 95.3% |
| Re-captions | 382 | 22.3% | 51.0% | 12.6% | 85.9% |
| Claim | 1,703 | 0.1% | 0.0% | 5.5% | 5.6% |
| Stickers | 460 | 1.1% | 0.0% | 6.7% | 7.8% |
| Line below the frame | 646 | 0.0% | 2.6% | 0.9% | 3.6% |
| App interface | 6,944 | 0.1% | 0.0% | 0.3% | 0.4% |
| Chat | 1,997 | 0.0% | 0.0% | 0.1% | 0.1% |

![](figures/fig6_provenance.png)

Fig. 6. (a) Share of the recognized lines kept as query text, by the layer they were drawn on and by how they were kept (test, re-edited screenshots in which the frame was anchored). (b) Share of searches whose first item comes from the town named in the claim, for the text channel alone (light) and for the fused methods (dark); the dashed line is the share expected by chance.

Fig. 6(b) shows what the provenance rules do to the search. Text search over all lines of the screenshot ended at an item of the claimed town for 66.1% of the screenshots, about eight times as often as chance (8.2%); B-Trim's text, which adds the mirror reading and gives the lines outside the detected picture half weight, lowered this to 51.4%, and the provenance-weighted text of the method to 20.0%. The fused methods showed the same order (61.3%, 48.0% and 16.0%). The misdirection that remains in the method comes mostly from the screenshots without anchors, for which it returns B-Trim's ranking: they account for 172 of the 184 fused searches that ended in the claimed town, and 196 of 230 with the text alone. Where the frame was anchored, 1.3% of the searches ended at an item of the claimed town, below chance, against 72.6% where it was not.

### 6.5 Ablation

Table 7 and Fig. 7 change one part of the method at a time. Every part contributed. The variant that takes the frame from border detection uses the bounding box of the first detected picture, with independent horizontal and vertical scales and both orientations kept. It has no anchors, so that no line counts as the station's, and it falls back to B-Trim for the 455 screenshots (39.5%) in which no picture was detected. It lowered R@1 the most, to 0.181, below even B-Trim's text alone (0.332). The provenance rules and the mask need the right frame: in the 697 screenshots with a detected picture, only 26.1% of the station's lines were kept as query text, while where the border was right (90 screenshots) the variant found 0.856 of the source items, against 0.789 for B-Trim. Without the mirror anchoring pass, which leaves 632 screenshots to the fallback, R@1 fell to 0.476, without the re-ranking to 0.533, and with every line weighted equally to 0.598, while the misdirection rose from 16.0% to 29.1%. Each channel alone fell well short of the two together (text 0.503, picture 0.404). The weights of Eq. (6) mattered less: setting the weight of the re-captions to zero cost 0.019 and that of the other lines 0.028, and giving the other lines full weight changed R@1 by +0.004 [-0.002, +0.010].

Table 7. Ablation on the re-edited screenshots: each row changes one part of the method. Every variant returns B-Trim's ranking (for the single-channel variants, B-Trim's picture or text alone) where it has no frame: the full method and most variants for 237 screenshots, the variant without the mirror pass for 632 and the variant with the frame from border detection for 455. ΔR@1 is the paired difference from the full method with its 95% interval.

| Variant | R@1 | ΔR@1 [95% interval] | Loc | Mis |
|:------------------------------|------:|:--------------------------|------:|------:|
| Full method | 0.678 | | 0.598 | 16.0% |
| Frame by border detection | 0.181 | -0.497 [-0.529, -0.462] | 0.122 | 41.5% |
| No mirror anchoring pass | 0.476 | -0.202 [-0.225, -0.178] | 0.393 | 29.8% |
| All lines weight 1 | 0.598 | -0.080 [-0.100, -0.059] | 0.536 | 29.1% |
| Re-captions weight 0 | 0.659 | -0.019 [-0.030, -0.009] | 0.558 | 16.1% |
| Other lines weight 0 | 0.650 | -0.028 [-0.038, -0.018] | 0.559 | 16.1% |
| Other lines weight 1 | 0.682 | +0.004 [-0.002, +0.010] | 0.602 | 16.1% |
| No re-ranking | 0.533 | -0.145 [-0.171, -0.117] | 0.405 | 17.2% |
| Text channel only | 0.503 | -0.175 [-0.205, -0.144] | 0.420 | 20.0% |
| Picture channel only | 0.404 | -0.274 [-0.309, -0.240] | 0.326 | 4.3% |

![](figures/fig7_ablation.png)

Fig. 7. Change in R@1 when one part of the method is removed or changed, with 95% intervals of the paired difference, source items resampled (test, re-edited screenshots).

### 6.6 Failures

Table 8 sorts the re-edited screenshots by the outcome of the registration. Where two or more lines anchored the frame correctly, the method found the source item for 0.912 of the screenshots, and where a single line anchored it correctly, for 0.880; these screenshots account for 8.9% and 10.0% of the 371 misses. A wrong registration still left 0.648 of its screenshots traced, partly because the matched lines remain query text even when the frame they propose is wrong, and caused 21.8% of the misses. The largest share of the misses, 59.3%, came from the 237 screenshots in which no line anchored, where the method returns B-Trim's ranking and found 0.072 of the source items. Section 6.3 describes them.

Table 8. Results of the proposed method by the outcome of the registration (re-edited test screenshots). Share: share of the screenshots; share of misses: the row's share of the 371 screenshots whose source item was not ranked first. Shares may not add to 100% because of rounding.

| Registration | n | Share | R@1 | Loc | Share of misses |
|:------------------------------------|-----:|------:|------:|------:|-----------:|
| Correct, two or more anchor lines | 377 | 32.7% | 0.912 | 0.820 | 8.9% |
| Correct, one anchor line | 308 | 26.7% | 0.880 | 0.812 | 10.0% |
| Anchored, but wrong | 230 | 20.0% | 0.648 | 0.522 | 21.8% |
| No anchor (B-Trim) | 237 | 20.6% | 0.072 | 0.042 | 59.3% |

### 6.7 Design choices and sensitivity

The thresholds of the registration and the constants of the provenance rules were set on the development archive. There the method ranked the source item first for 0.646 of the re-edited screenshots, against 0.342 and 0.188 for B-Trim and B-Shot in their best configurations, and masking the added lines in addition to restricting the comparison to the window raised R@1 from 0.633 to 0.646. The fusion, the weight $w_o$ and the numbers of candidates had been fixed in advance and were kept, although on the development set full weight for the other lines (0.650), query-adaptive fusion weights (0.654) and $\Delta = 2$ s (0.650) did slightly better than the settings used (0.646), by one or two of the 240 screenshots. On the test screenshots, varying the registration thresholds one at a time changed the share of correct registrations by a few points at most, from 59.5% with the values used (Table 5): 57.1%, 58.2% and 58.9% with $\theta_a$ at 0.6, 0.7 and 0.9, where the lower thresholds anchored more screenshots (84.5% at 0.6) but not more correctly; 59.2% and 59.5% with $\tau_s$ of 0.04 and 0.16; and 56.9% and 60.3% with $\tau_p$ of 0.015 and 0.06. A minimum line length of three characters instead of four gave 60.4%, slightly more, and five characters 53.7%. The height limit $h_{\max}$ and the zones of Eq. (6) were not varied. Fig. 8 varies the three parameters of the matching. R@1 hardly depended on the number of visual candidates: with $K_v$ = 8 and 16 it was 0.671 and 0.677, against 0.678 with 24. The keyframes of the text candidates mattered more: without them ($K_t = 0$) R@1 fell to 0.636, with two items it was 0.655, and it was still rising at $K_t = 4$, the largest value tried. The time window of the fusion hardly mattered: with $\Delta$ = 2 s, R@1 and Loc were 0.681 and 0.609, slightly better than with 6 s (0.678 and 0.598), and with 12 s 0.678 and 0.582.

![](figures/fig8_sensitivity.png)

Fig. 8. Sensitivity of R@1 to the number of visual candidates re-ranked ($K_v$), the number of text items whose keyframes join the candidates ($K_t$) and the time window of the fusion ($\Delta$); dotted lines mark the values used (test, re-edited screenshots).

### 6.8 Cost

A re-edited screenshot in which a line anchored cost 9.84 s of single-thread CPU time on average, and one that fell back to B-Trim 3.77 s (Table 9). Reading the screenshot took 1.87 s. The mirror reading, needed for 22 of the 40 sampled screenshots (54.9% of all re-edited ones), added 0.97 s on average over the sample; the registration, the provenance rules and the native view together took less than 30 ms. The window-consistent re-ranking is the most expensive step, 7.12 s for about 73 candidate descriptions, because every candidate keyframe is described again under the query's mask (98 ms each), twice for the 13 frames that rest on a single anchor and keep both orientations. It can be traded for speed: with a third of the visual candidates ($K_v = 8$), about 51 descriptions remain, since the keyframes proposed by the text stay, which would take about 4.97 s, and R@1 was 0.671.

Table 9. Single-thread CPU time (process time) per re-edited screenshot, on 40 test screenshots taken at equal intervals: the 29 in which a line anchored, with both orientations re-ranked for a single anchor, and the 11 that fell back to B-Trim (last row).

| Step | Time |
|:--|--:|
| OCR of the screenshot | 1.87 s |
| OCR of the mirror image (when needed; mean over the anchored) | 0.69 s |
| Archive text anchors and consensus | 7.0 ms |
| Window, provenance, mask and native view | 15.1 ms |
| Description of the native view | 0.13 s |
| Visual and text search | 5.9 ms |
| Window-consistent re-ranking (about 73 descriptions) | 7.12 s |
| Fusion | 1.1 ms |
| Total, anchored | 9.84 s |
| Total, falling back to B-Trim | 3.77 s |

## 7. Discussion

### 7.1 Answers to the research questions

RQ1 asked whether archive text anchors recover the geometry of re-edited frames where border trimming fails. In part: the anchors gave a frame for 79.4% of the re-edited screenshots and a correct one for 59.5% (74.9% of those anchored), against 7.8% for border detection, and the anchors worked in the layouts in which border detection found no frame, the blurred fill (65.9%) and the zoomed crop (49.5%). Two or more agreeing lines made the registration reliable (93.1% correct); a single line, especially a re-caption that repeats a covered subtitle, made it fragile (60.4%). The mirror reading made mirrored frames nearly as tractable as the others.

RQ2 asked whether separating the text by provenance keeps the claim from pulling the search toward other items without losing the station's own text. Where the frame was anchored, it does: the rules set aside 94.4% of the claim lines and nearly all interface and chat lines while keeping 95.3% of the station's lines and 85.9% of the re-captions, and only 3.7% of the text searches ended in the claimed town. Over all screenshots the share was 20.0%, against 66.1% for the text of the whole screenshot, still above chance (8.2%) because of the screenshots that fall back to B-Trim. Giving every line the same weight raised the fused share from 16.0% to 29.1% and lowered R@1 by 0.080.

RQ3 asked how well the method traces re-edited screenshots compared with the obvious approaches and where it fails. It ranked the source item first for 0.678 of the re-edited screenshots, against 0.332 for border trimming with a mirror retry and 0.225 for the screenshot as it is, each with its text alone, its strongest configuration. It was better under every re-editing operation, most of all with a blurred fill, where border detection finds no frame. Its failures were concentrated in the screenshots in which no line of the station's text could be matched: they made up 20.6% of the screenshots but 59.3% of the misses, and there the method can do no better than B-Trim. On clean screenshots of the player it was worse than whole-image search (0.771 against 0.896): 7 of them were registered wrongly, and on an unedited frame the provenance weights and the mask of the logo zone remove evidence that the frame shares with its keyframe.

### 7.2 Designs that did not work

Two other ways of locating the frame were tried on the development set and abandoned. The first used the station's caption templates instead of its archive: every recognized line was redrawn in each template its text fitted (font, size, colour, background) and compared with the screenshot by masked normalized cross-correlation. The added text, however, correlated with the templates as well as the station's lines did, partly because some of it is drawn in the station's own font (30% of the re-captions and 20% of the claims). The best template score of a line of the source frame had a median of 0.56, that of an added line 0.61, and registration with templates was correct for only 21.2% of the development screenshots, with the orientation counted strictly, against 55.0% with archive text anchors. What the archive adds is the content of the line and its place: a claim drawn in the station's font matches no archive line.

The second design confirmed a single-line anchor against the archive keyframe in which its line, if specific to an item, had first been read, matching the screenshot with that keyframe over scales from 0.55 to 1.25 of the anchored scale and both orientations. The confirmation did not help. Used as a gate on single-line anchors, with a threshold of 0.45 on the masked normalized cross-correlation, it rejected some frames without raising the share of correct ones among those accepted (71.1% against 72.9%), so that 52.5% of the screenshots were registered correctly, against 55.0% without it; a stricter threshold of 0.55 raised the share among the accepted to 74.0% but left only 51.2% registered correctly. When the refined transform replaced the anchored one, only 36.7% were correct. The keyframe can be several seconds away from the moment of the screenshot, and the camera moves in between; the overlaid text, which does not move, is the better reference.

A third finding concerns cost. Pooling cached feature maps over the cells of the mask, which would avoid describing every candidate again in the re-ranking, lowered R@1 on the development set from 0.646 to 0.575, which suggests that query and candidate must be treated identically before the network, not only after it.

### 7.3 Deployment

Most of what the method needs from the archive is already produced by indexing for search: the lines read in the keyframes with their boxes, the speech transcript and the keyframe descriptors. The re-ranking also needs the keyframe proxies, which an archive keeps anyway, and the rules of Eq. (6) and the mask need the subtitle zone, the logo zone and $h_{\max}$ of the station's graphics. Here they were set by hand on the development archive; for another station they would have to be set once, for example from the boxes of the lines its archive holds. In the measurement of Section 6.8, a screenshot in which a line anchored cost about 9.84 s of single-thread CPU time, mostly the OCR of the screenshot (1.87 s), the mirror reading when nothing anchors and the re-ranking (7.12 s), and one that fell back to B-Trim 3.77 s. The provenance report is the part a refutation uses directly: it lists the station's own lines, which name the original place and topic, next to the added claim, and the transform shows how the frame was mirrored, cropped and placed. For the 20.6% of the screenshots in which no line anchors, the method returns only an item and a time.

### 7.4 Limitations and threats to validity

The evaluation has several limitations. First, the archive and the screenshots are generated replays, not broadcast footage and real re-shares. The scenes are procedural and the station's text is rendered cleanly, so OCR reads it more reliably than in a real archive. The re-editing operations follow the types named in regulators' notices and copy-detection benchmarks, but their parameters and shares are the authors' choices, not measurements of real rumours; the results by operation (Table 4, Fig. 4) are therefore more informative than the overall rate, which depends on the mix. Second, a single generator with one station's graphics drew both the development and the test archive, and the constants of the method (the subtitle zone of Eq. (6), the logo zone and $h_{\max}$) were set for that layout, which the generator also used to place most re-captions. The test thus measures the method within one station's layout. Third, the re-captions are produced by a simulated recognizer, not by a real captioning tool, and with the same model of errors as the archive's speech transcript, which may let them match the archive's speech more easily than the output of a different, real captioner would. Fourth, every claim in the query set names another town of the county, which makes the misdirection measurable; real claims may name no place, and then this kind of misdirection does not arise. Fifth, the method depends on the station's text surviving in the screenshot: when the subtitles are covered, the logo is cut and no other caption is visible, it can do no better than B-Trim, and a re-caption that repeats a subtitle in the station's own style and size would be taken for the subtitle. Sixth, the archive must have read the line: keyframes every 2 s miss some short subtitles, and an archive indexed more sparsely would anchor fewer screenshots. Finally, the test archive of 240 items is small; with a larger archive, more archive lines would match a screenshot line by chance, which the consensus of Eq. (5) has to absorb.

## 8. Conclusion

The problem addressed here arises whenever a rumour built on old local footage is refuted: a newsroom holds a screenshot of a re-shared clip and must find the item it came from in its own archive. The frame of such a screenshot has lost its geometry, and its text mixes the station's captions with a claim written to point elsewhere. The method answers both with what indexing already knows, the archive's own record of its on-screen text, which locates the frame and tells the station's lines from the added ones.

In the replays, locating the frame was the decisive step. Where two or more lines anchored it correctly, the source item was found for 0.912 of the screenshots; where no line anchored it, for 0.072. Overall the method found 0.678 of the source items, 2.0 times as many as the strongest baseline, and it lowered the share of text searches led to the claimed town from 66.1% to 20.0%. Three weaknesses remain. A single anchor line, often a re-caption, can place the frame wrongly; screenshots whose station text cannot be matched fall back to border trimming; and on unedited screenshots the method was worse than whole-image search, which a deployment can run alongside it.

Future work will evaluate the method on real re-shared screenshots collected by a newsroom and on archives indexed with real speech recognition. The station's caption templates could refine anchors once the archive has proposed them. A check of the claim against the source item would let the report state not only where the footage comes from but also how the claim differs from what the station reported.

## Acknowledgements

The authors thank the editors of the Xiuchuan County Converged Media Centre for describing how rumour screenshots reach the newsroom and how they are verified.

## Funding

This work was supported in part by the Science and Technology Program of Ganbei University of Science and Technology under Grant GBUST-KJ2025-114.

## References

[1] Cyberspace Administration of China, 2025. 网信公安联合打击网络谣言 整治AI制假信息 清理“韦东奕”仿冒账号 拘留处罚恶意造谣者 [Cyberspace and public security authorities jointly fight online rumours, rectify AI-faked information, remove accounts impersonating “Wei Dongyi” and detain and punish malicious rumour-makers], 9 July 2025. https://www.cac.gov.cn/2025-07/09/c_1753775015434491.htm (accessed 18 December 2026).

[2] Secretariat of the Office of the Central Cyberspace Affairs Commission, 2025. 关于开展“清朗·整治‘自媒体’发布不实信息”专项行动的通知 [Notice on launching the special campaign “Qinglang: rectifying false information published by self-media”], 24 July 2025. https://www.cac.gov.cn/2025-07/29/c_1755503642582366.htm (accessed 18 December 2026).

[3] The Beijing News, 2025. 将境外赌场视频“嫁接”到本地游戏厅捏造谣言，发布者被行政处罚 [A rumour fabricated by “grafting” a video of a casino abroad onto a local games hall: the poster receives an administrative penalty], 30 December 2025. https://m.bjnews.com.cn/detail/1767097546168583.html (accessed 18 December 2026).

[4] China Internet Joint Rumor Refutation Platform, 2026. 盘点2025年度网络热点谣言，新的一年可别再传了！ [A review of the trending online rumours of 2025: do not pass them on in the new year!], republished by Beijing Daily, 23 January 2026. https://news.bjd.com.cn/2026/01/23/11542269.shtml (accessed 18 December 2026).

[5] Li, K., Chen, Z., Li, L., Li, K., 2024. The impact of title features on the communication effect of county-level converged media centers' WeChat official accounts: Taking Guangxi as an example. IEEE Access 12, 136837–136844.

[6] Zheng, S., 2022. 明查·工具箱｜冒用或拼接，那些新瓶装旧酒的假视频怎么破？ [Fact-check toolbox: misappropriated or spliced — how to expose fake videos that pour old wine into new bottles], The Paper, 4 June 2022. https://m.thepaper.cn/newsDetail_forward_18414695 (accessed 18 December 2026).

[7] Douze, M., Tolias, G., Pizzi, E., Papakipos, Z., Chanussot, L., Radenovic, F., et al., 2021. The 2021 image similarity dataset and challenge. arXiv preprint arXiv:2106.09672.

[8] Pizzi, E., Kordopatis-Zilos, G., Patel, H., Postelnicu, G., Ravindra, S.N., Gupta, A., et al., 2023. The 2023 video similarity dataset and challenge. arXiv preprint arXiv:2306.09489.

[9] Pizzi, E., Roy, S.D., Ravindra, S.N., Goyal, P., Douze, M., 2022. A self-supervised descriptor for image copy detection. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 14512–14522.

[10] Wang, W., Sun, Y., Zhang, W., Yang, Y., 2021. D²LV: A data-driven and local-verification approach for image copy detection. arXiv preprint arXiv:2111.07090.

[11] Qi, P., Bu, Y., Cao, J., Ji, W., Shui, R., Xiao, J., et al., 2023. FakeSV: A multimodal benchmark with rich social context for fake news detection on short video platforms. In: Proceedings of the AAAI Conference on Artificial Intelligence 37 (12), pp. 14444–14452.

[12] Bu, Y., Sheng, Q., Cao, J., Qi, P., Wang, D., Li, J., 2024. FakingRecipe: Detecting fake news on short video platforms from the perspective of creative process. In: Proceedings of the 32nd ACM International Conference on Multimedia, pp. 1351–1360.

[13] Abdelnabi, S., Hasan, R., Fritz, M., 2022. Open-domain, content-based, multi-modal fact-checking of out-of-context images via online resources. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 14920–14929.

[14] Qi, P., Yan, Z., Hsu, W., Lee, M.L., 2024. SNIFFER: Multimodal large language model for explainable out-of-context misinformation detection. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 13052–13062.

[15] Bu, Y., Sheng, Q., Cao, J., Qi, P., Wang, D., Li, J., 2023. Combating online misinformation videos: Characterization, detection, and future directions. In: Proceedings of the 31st ACM International Conference on Multimedia, pp. 8770–8780.

[16] Jin, Z., Cao, J., Guo, H., Zhang, Y., Luo, J., 2017. Multimodal fusion with recurrent neural networks for rumor detection on microblogs. In: Proceedings of the 25th ACM International Conference on Multimedia, pp. 795–816.

[17] Wang, Y., Ma, F., Jin, Z., Yuan, Y., Xun, G., Jha, K., et al., 2018. EANN: Event adversarial neural networks for multi-modal fake news detection. In: Proceedings of the 24th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pp. 849–857.

[18] Luo, G., Darrell, T., Rohrbach, A., 2021. NewsCLIPpings: Automatic generation of out-of-context multimodal media. In: Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing, pp. 6801–6817.

[19] Jiang, Y.-G., Jiang, Y., Wang, J., 2014. VCDB: A large-scale database for partial copy detection in videos. In: Fleet, D., Pajdla, T., Schiele, B., Tuytelaars, T. (Eds.), Computer Vision – ECCV 2014, Part IV. Lecture Notes in Computer Science, vol. 8692. Springer, Cham, pp. 357–371.

[20] Jiang, Q.-Y., He, Y., Li, G., Lin, J., Li, L., Li, W.-J., 2019. SVD: A large-scale short video dataset for near-duplicate video retrieval. In: Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV), pp. 5280–5288.

[21] He, S., Yang, X., Jiang, C., Liang, G., Zhang, W., Pan, T., et al., 2022. A large-scale comprehensive dataset and copy-overlap aware evaluation protocol for segment-level video copy detection. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 21054–21063.

[22] He, S., He, Y., Lu, M., Jiang, C., Yang, X., Qian, F., et al., 2023. TransVCL: Attention-enhanced video copy localization network with flexible supervision. In: Proceedings of the AAAI Conference on Artificial Intelligence 37 (1), pp. 799–807.

[23] Wang, W., Sun, Y., Yang, Y., 2023. Feature-compatible progressive learning for video copy detection. arXiv preprint arXiv:2304.10305.

[24] Zhou, W., Lu, Y., Li, H., Song, Y., Tian, Q., 2010. Spatial coding for large scale partial-duplicate web image search. In: Proceedings of the 18th ACM International Conference on Multimedia, pp. 511–520.

[25] Fischler, M.A., Bolles, R.C., 1981. Random sample consensus: A paradigm for model fitting with applications to image analysis and automated cartography. Communications of the ACM 24 (6), 381–395.

[26] Moreira, D., Bharati, A., Brogan, J., Pinto, A., Parowski, M., Bowyer, K.W., et al., 2018. Image provenance analysis at scale. IEEE Transactions on Image Processing 27 (12), 6109–6123.

[27] Du, Y., Li, C., Guo, R., Yin, X., Liu, W., Zhou, J., et al., 2020. PP-OCR: A practical ultra lightweight OCR system. arXiv preprint arXiv:2009.09941.

[28] Cui, C., Sun, T., Lin, M., Gao, T., Zhang, Y., Liu, J., et al., 2025. PaddleOCR 3.0 technical report. arXiv preprint arXiv:2507.05595.

[29] Liao, M., Wan, Z., Yao, C., Chen, K., Bai, X., 2020. Real-time scene text detection with differentiable binarization. In: Proceedings of the AAAI Conference on Artificial Intelligence 34 (7), pp. 11474–11481.

[30] Wu, W., Zhao, Y., Li, Z., Li, J., Zhou, H., Shou, M.Z., Bai, X., 2025. A large cross-modal video retrieval dataset with reading comprehension. Pattern Recognition 157, 110818.

[31] Gao, Z., Zhang, S., McLoughlin, I., Yan, Z., 2022. Paraformer: Fast and accurate parallel Transformer for non-autoregressive end-to-end speech recognition. In: Proceedings of Interspeech 2022, pp. 2063–2067.

[32] Robertson, S., Zaragoza, H., 2009. The probabilistic relevance framework: BM25 and beyond. Foundations and Trends in Information Retrieval 3 (4), 333–389.

[33] He, K., Zhang, X., Ren, S., Sun, J., 2016. Deep residual learning for image recognition. In: Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), pp. 770–778.

[34] Radenović, F., Tolias, G., Chum, O., 2019. Fine-tuning CNN image retrieval with no human annotation. IEEE Transactions on Pattern Analysis and Machine Intelligence 41 (7), 1655–1668.

[35] PaddlePaddle Authors, 2026. PaddleOCR, version 3.7.0, with the PP-OCRv6 models [software], released 11 June 2026. https://github.com/PaddlePaddle/PaddleOCR/releases/tag/v3.7.0 (accessed 19 December 2026).

[36] Zheng, L., Wang, S., Tian, L., He, F., Liu, Z., Tian, Q., 2015. Query-adaptive late fusion for image search and person re-identification. In: Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), pp. 1741–1750.

[37] RapidAI, 2026. RapidOCR, version 3.10.1 [software], released 8 December 2026. https://github.com/RapidAI/RapidOCR/releases/tag/v3.10.1 (accessed 19 December 2026).
