Modified FitData.C so that the polynomial fits are 2d if the mesh is 2d in curved geometry (assuming empty front and back patches).

### Debugging
To view owner/neighbour stencil weights, add the following to fvSolution

    debug
    {
        interpolationWeightsFaceIndex  <faceI>;
    }

where `<faceI>` is the desired face index, which can be found using [[gmtFoam]].  Two files will be created in the `constant` directory, one for the owner side and another for the neighbour side.

To plot the weights, use a gmtFoam script such as this

    FoamFile {
        version         1.4;
        format          ascii;

        root            "";
        case            "";
        instance        "constant";
        local           "";

        class           dictionary;
        object          gmtDict;
    }

    projection "X8i/5i";
    projection2D XZ;
    separateLegend false;
    plotBoundaryDots false;
    plotZeroValuePolys false;

    FieldsToPlot (
            [ownerWeights1180 rawValues -1.0 1.0 0.1 "$GMTU/colours/red_white_blue.cpt"]
            [none mesh "gray"]
            [ownerWeights1180 rawBoundaryValues -1.0 1.0 0.1 "$GMTU/colours/red_white_blue.cpt"]
    );

    region "-2e3/2e3/0/3e3";
    boundaryMarks "1e3/1e3WSen";
