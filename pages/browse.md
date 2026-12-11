---
title: Search
layout: browse
permalink: /search.html
# see _data/config-search.csv for display options
# the Search visualization will be added below the content in this file
---

<div class="mt-4 text-start">
  <ul class="nav nav-tabs small search-tabs" role="tablist">
    <li class="nav-item" role="presentation">
      <button class="nav-link active" id="tips-tab"
              data-bs-toggle="tab" data-bs-target="#tips"
              type="button" role="tab" aria-controls="tips"
              aria-selected="true">Search tips</button>
    </li>
    <li class="nav-item" role="presentation">
      <button class="nav-link" id="warning-tab"
              data-bs-toggle="tab" data-bs-target="#warning"
              type="button" role="tab" aria-controls="warning"
              aria-selected="false">Sensitive content warning</button>
    </li>
  </ul>

  <div class="tab-content border border-top-0 p-3 small">
    <div class="tab-pane fade show active" id="tips"
         role="tabpanel" aria-labelledby="tips-tab">
      <ul>
        <li>Type in the search box to find stories</li>
        <li>Click a title or “More about this story" for further details about the tale</li>
        <li>Click story element buttons to filter results</li>
        <li>Use the “Sort by” options to change the order of results displayed.</li>
      </ul>
    </div>
    <div class="tab-pane fade" id="warning"
         role="tabpanel" aria-labelledby="warning-tab">
      <p>Fairy tales deal directly and in code with many issues of sensitivity.</p>
      <p>This may be a safe way for you to approach these issues, or it may not.</p>
      <p>We have placed warnings on stories which may feature distressing content.</p>
      <p>Please take care and seek support if needed.</p>
    </div>
  </div>
</div>
