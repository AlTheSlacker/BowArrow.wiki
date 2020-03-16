The bow controls the reloading of arrows and the initial launch velocity of the arrow.

maxDrawDistance determines how far back the bow string can be pulled from the grip. The string's initial position is offset from the grip by the braceHeight, so the energy storage part is the displacement between braceHeight and maxDrawDistance.

maxDrawForce is the force required to pull the bow string back to the maxDrawDistance.

This basic model assumes a linear force relationship between zero and maximum deflection. This is reasonably accurate for a conventional longbow, but not at all accurate for a compound bow. The energy stored in the bow is equal to an integration of the force-displacement curve. For a linear relationship it can trivially be calculated as the force * displacement * 0.5. If you want it to work for a compound bow, just add some extra force / displacement profiles.

Once energy is known, the initial velocity of the arrow is calculated by re-arranging e = 0.5 m v^2