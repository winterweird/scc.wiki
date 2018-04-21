# Window

This page describes the Window class defined in `window.hpp`.

## Table of contents:

- [class Window](#class-window)
  - [Description](#description)
  - [Constructors](#constructors)
  - [Fields](#fields)
  - [Methods](#methods)

## class Window

### Description

The Window class is a quick and simple way to create an SDL_Window. Usually the window is the first thing your application creates, as it allows you to draw things to the screen.

---

### Constructors

TODO

---

### Fields

#### Table of contents
- [static const int DEFAULT_WIDTH](#default_width--int)
- [static const int DEFAULT_HEIGHT](#default_height--int)
- [static const int DEFAULT_INIT_FLAGS](#default_init_flags--int)
- [std::unique_ptr\<Renderer\> renderer](#renderer--stdunique_ptrrenderer)
- [std::unique_ptr\<GLContext\> context](#context--stdunique_ptrglcontext)

---

#### DEFAULT_WIDTH : int

**Access:** public

**Modifiers:** `static const`

**Initial value:** 800

---

#### DEFAULT_HEIGHT : int

**Access:** public

**Modifiers:** `static const`

**Initial value:** 600

---

#### DEFAULT_INIT_FLAGS : int

**Access:** public

**Modifiers:** `static const`

**Initial value:** 0

---

#### renderer : [std::unique_ptr](http://en.cppreference.com/w/cpp/memory/unique_ptr)\<[Renderer](Renderer)\>

**Access:** public

**Modifiers:** none

**Initial value:** nullptr

---

#### context : [std::unique_ptr](http://en.cppreference.com/w/cpp/memory/unique_ptr)\<[GLContext](GLContext)\>

**Access:** public

**Modifiers:** none

**Initial value:** nullptr

---

### Methods

TODO
