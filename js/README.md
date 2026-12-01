Moby Carousel Library
=====================

The Moby Carousel provides a carousel is written for this module, with no
external library dependencies.

- Follows the
  [WAI-ARIA carousel pattern](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/):
  labeled previous and next buttons (44px), a dot for each slide, slide
  positions announced to screen readers, slides out of view kept from being
  focused, and no automatic rotation.
- Uses the browser's own sideways scrolling with snap points, so swiping feels
  native on touch screens, and the slides can still be scrolled without
  JavaScript.
- Respects reduced motion and Windows high contrast mode, and pauses videos
  that are moved away from.
- Gives every slide the shape of the tallest photo or video, within limits, so
  the page doesn't jump. A single item is shown on its own, without controls.

Photos and videos never grow wider than the content area. Themes can restyle
the carousel with the CSS custom properties listed in `css/moby.carousel.css`.

### Carousel libraries

These were considered before writing the carousel from scratch:

- [Splide](https://splidejs.com/) (MIT): the best accessibility of the
  libraries, with touch support, but about 30 KB, and it re-implements
  swiping in JavaScript.
- [Swiper](https://swiperjs.com/) (MIT): full featured and widely used, but
  large (40 KB or more), and its accessibility module needs care to set up.
- [Embla Carousel](https://www.embla-carousel.com/) (MIT): small and
  well-built, but it provides no buttons, dots, or ARIA; those would have to be
  written anyway.
- [Glide.js](https://glidejs.com/) (MIT): small, but weak on accessibility and
  little maintained.
- [Flickity](https://flickity.metafizzy.co/): needs a commercial license for
  non-GPL use, and its accessibility is limited.

Native scroll snapping gives touch behavior as good as these libraries, so the
carousel only needed a small script for the buttons, dots, and ARIA.
