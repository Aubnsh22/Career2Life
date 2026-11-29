# Career2Life

An Angular prototype for exploring the transition from student life to work. The interface combines a visual journey map, animated sections, and a salary-prediction concept.

## What is implemented

- Responsive Angular landing page and interactive journey-map component.
- Frontend animations and visual assets for the career journey.
- A "Predict my salary" call to action as a design concept. The repository does not currently contain a working prediction API; `api.py` is empty. The bundled model file is not connected to the UI.

This distinction matters: the current repository demonstrates interface design and Angular implementation, not a validated salary model or deployed prediction product.

## Structure and local run

`src/app/` contains the application and journey-map component. `public/` holds the images and audio used by the interface.

```bash
npm ci
npm start
```

Open the local address printed by Angular. For a production build, run `npm run build`.

## Next engineering steps

Connect the prediction form to an API, document the model's training data and evaluation, and add integration tests for the complete user flow before presenting salary estimates as a product feature.
