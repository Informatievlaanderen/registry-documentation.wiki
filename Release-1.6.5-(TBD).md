# Release 1.6.5 (TBD)

These release notes document all functionality from a technical point of view.

## Changes

* Feat: Provide generated C# API client at https://docs.basisregisters.vlaanderen.be/clients/csharp/v1
* Feat: Provide generated jQuery API client at https://docs.basisregisters.vlaanderen.be/clients/jquery/v1
* Feat: Provide generated Angular API client at https://docs.basisregisters.vlaanderen.be/clients/angular/v1
* Feat: Provide generated AngularJS API client at https://docs.basisregisters.vlaanderen.be/clients/angularjs/v1

## Advice

* Use `https://api.basisregisters.vlaanderen.be/v1/` as the root instead of `https://basisregisters.vlaanderen.be/api/v1/` to be future-proof.
* Supported query parameters can be found at [docs.basisregisters.vlaanderen.be](https://docs.basisregisters.vlaanderen.be/), previously unsupported query parameters containing a `.` in them now throw an error to clearly define they have not been applied.

## Updated Components

Click the version number to see the code changes for each component.

| Component | Version |
| --- | --- |
| [Public Api](https://github.com/Informatievlaanderen/public-api) | [4.1.0](https://github.com/Informatievlaanderen/public-api/compare/v4.1.0...v4.1.0) |
