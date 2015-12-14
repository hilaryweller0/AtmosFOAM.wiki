Modified FitData.C so that the polynomial fits are 2d if the mesh is 2d in curved geometry (assuming empty front and back patches).

### Debugging
To view owner/neighbour stencil weights, add the following to fvSolution

    debug
    {
        interpolationWeightsFaceIndex  <faceI>;
    }

where `<faceI>` is the desired face index, which can be found using [[gmtFoam]].  Two files will be created in the `constant` directory, one for the owner side and another for the neighbour side.