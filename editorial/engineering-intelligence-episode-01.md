# Engineering Intelligence — Episode 01 publication hold

Article: _posts/2026-12-28-exploring-ai-as-a-software-engineer.md
Title: Where AI Fits in a Software System
Status: Shelved in _posts at the author's request, with published: false. The filename uses the holding date 28 December 2026; final publication still requires separate approval and a date review.

The original article was prepared from the author-supplied file. On 1 January 2027, the author requested a stronger opening and a capstone-driven Engineering Intelligence series. The held draft now describes the Enterprise Agentic Intelligence Platform (EAIP), with Episode 01 as its deterministic tool boundary. The source-code and roadmap links are populated; the video link is still required. The article was initially shelved in _drafts and has now been moved to _posts with published: false under the author's explicit instruction. The holding filename does not establish publication approval.

## Release checklist

- Receive the published Episode 01 YouTube URL, verify it resolves to the intended video, and replace the held video-link comment with the verified link.
- Completed: the author requested the source link. https://github.com/MickPunungwe3000/engineering-intelligence returned HTTP 200 and is now linked in the article and source_code_url frontmatter.
- Check the released code and unit tests against the snippets, fictional readings, validation behaviour and claims in the article. The supplied source ZIP was reviewed and its ten unit tests and four-request demo passed locally before repository creation. Recheck against the final public source revision when approving publication.
- source_code_url is populated. Update youtube_url in frontmatter after verifying the final video link. Confirm the article's introductory experience statement is current at publication.
- Complete author/final editorial review. Do not infer publication approval from receiving either URL.
- Obtain explicit approval of the final article, publication date and publication. Then update the holding filename/date if necessary, set published: true, and remove resolved hold metadata. Do not publish automatically when links are supplied.
- Run source/build/generated-site checks and verify links, metadata, feed/sitemap and rendering. Request commit/push approval before deploying.
- Prepare a separate LinkedIn draft for author review once the article is approved. Never publish it directly.

Keep this hold file excluded from production. The author has authorized committing and pushing this unpublished hold. No existing published article, homepage or topic listing is changed. The article must remain absent from production pages, feeds and sitemaps.

## Source repository preparation

At the author's request, the ZIP's exact eight-file structure was placed in a separate repository and made public:

- Repository: https://github.com/MickPunungwe3000/engineering-intelligence
- Episode 01: https://github.com/MickPunungwe3000/engineering-intelligence/tree/main/episodes/01-tool-execution
- Initial source commit: 1dd55c7 (exact archive content; no inferred licence or additional episodes added).
- Capstone roadmap: https://github.com/MickPunungwe3000/engineering-intelligence/blob/main/docs/CAPSTONE_ROADMAP.md
- Updated documentation commits: aad18bb (roadmap), f582ebf (target diagram), eb1392f (repository README), a2472e7 (episode README). Existing Python implementation remains unchanged.
- Local verification: all ten supplied unit tests passed; the demo returned two successful reads and two rejected requests.

The article's source-code and capstone roadmap links are populated. The YouTube URL remains unset. Keep published: false until the author supplies the YouTube link and explicitly approves publication; adding the GitHub link is not publication approval.
