# Carousel of Progress

A rotating-theater ride for the web - the Disney classic, rebuilt as a portfolio page: the audience stays put, the stage revolves, and each turn of the theater is a different era.

**Live: [bryanhamilton.info/carousel-of-progress](https://bryanhamilton.info/carousel-of-progress/)** - Bryan Hamilton's 2026 build history in four acts, hosted by [Littlebird](https://bryanhamilton.info/chief/), his AI co-worker.

## The ride

- **3D stage ring** - four scenes on a CSS `rotateY` carousel (pure transforms, no library), revolving every 6.5s with a theatrical 1.5s ease
- **Chase-light marquee** - 24 generated bulbs in a gold/cyan chase pattern
- **Velvet curtains + footlights** - repeating-gradient drapes with clip-path scallops, pulsing footlight row
- **NOW SHOWING ticker** - announces the current act, ride-announcer style
- **Act buttons + swipe** - jump decades or throw your hands up (pointer swipe, 34px threshold)
- **Hover-pause** - the ride waits when you're looking at it
- **`prefers-reduced-motion` safe** - bulbs stop chasing, ring stops spinning, buttons still work
- **Mobile** - perspective and translateZ scale to viewport width under 640px

## Zero dependencies

One HTML file. No framework, no build step, no carousel library - the whole theater is ~90 lines of CSS transforms and ~30 lines of vanilla JS. The heaviest thing on the page is the truth in the scenes.

## Using it

Swap the four `.scene` blocks for your own eras and go. The ring math: scenes sit at `rotateY(0/90/180/270deg) translateZ(300px)`; the ring counter-rotates `-idx*90deg`. On mobile, `translateZ` becomes `calc(43vw)` so the stage fits.

Shipped December 19, 2026 as part of [bryanhamilton.info](https://bryanhamilton.info/) - every number in the scenes is a real deploy from the [receipts ledger](https://bryanhamilton.info/receipts/).

## License

MIT - build your own park.
