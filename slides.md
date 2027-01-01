---
# You can also start simply with 'default'
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Welcome to Computer Programming
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# open graph
# seoMeta:
#  ogImage: https://cover.sli.dev
# lineNumbers: true
favicon: '/img/favicon_c_new.png'

download: 'https://ruslylove.github.io/compro/slides.pdf'

presenter: Ruslee Sutthaweekul, PhD
semester: 1/2026
subject: 010153002 Computer Programming

addons:
  - slidev-addon-cpp-runner

c:
  compiler: 'gcc'
  standard: 'c17'
  optimization: 'O2'
  flags: '-Wall -Wextra -pedantic'
  alwaysShowCompilerOutput: true
---

# Welcome to {{ $slidev.configs.subject }}

Presented by {{ $slidev.configs.presenter }}

Semester {{ $slidev.configs.semester }}

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/ruslylove/compro" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->
---
hideInToc: true
---

# Contents

<Toc maxDepth='1' columns='1'/>
---
src: lectures/toc.md
---
