# Setting
* Invade dreams
    * modular
    * Environmental storytelling
* end
    * dream dies :(
# Mechanics
* End zone
    * door 
    * dreamer
        * Don't know what interaction will be. Eat them?
# Art
* "Whimsically horrific"
* Music
    * Craig
* Pixel art
    * Miwa (for now)
    * tim burton
    * nightwish
# Light mechaincs
* lighting
    * range
    * raycaster
* Lightsources
    * balls
    * mobile/immobile
* dimming lightsources
    * battery
    * mobile/stationary
* spotlights
    * rotating?
* lantern
    * player controlled
    * collision
* quantom switches

# Program organization
* ECM
* Abstract parent classes, concrete child classes
    * Collision
        * square
        * circle
    * lighting
        * none
        * lighting
        * dimming
    * move
    * draw
    * interact
        * pick-up
        * none
        * grab
# Example entities
* Player:
collision: standard
move: controller
draw: always
lighting: none

* crate:
collision: standard
move: physics
draw: lighted
interact: grab
lighting: none

* light source:
collision: sphere
move: physics
draw: lighted
interact: pickup
lighting: light/drawing