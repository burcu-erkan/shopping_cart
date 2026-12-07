# Project instructions

* This is a Create React App project using React 17, TypeScript 4.4, React Query 3, MUI 5, and styled-components 5.
* Work primarily in `src/`; keep the app entry in `src/index.tsx`, product/cart state in `src/App.tsx`, and reusable UI in `src/{Item,Cart,CartItems}.tsx`.
* Keep shared component props and the product/cart model in `src/App.tsx` unless there is a clear reason to move them; preserve `CartItemType.amount` semantics.
* Use functional components and React hooks. Update cart state immutably and return no cart entry with `amount === 0` when removing items.
* Reuse existing MUI components and styled-components patterns. Keep layout styles in `src/App.styles.ts` or colocated styled wrappers, rather than introducing a separate CSS system.
* Preserve loading and error behavior in `App`: show `LinearProgress` while loading and a user-visible error state on query failure.
* Fetch products through React Query from `https://fakestoreapi.com/products`; do not move the fetch into a component unless the data-flow requirements change.
* Use strict TypeScript patterns. Keep `tsconfig.json` behavior intact and avoid `any`, unnecessary casts, and new implicit types.
* When changing behavior, add focused Jest/React Testing Library tests beside the related source file. This repository currently has no test files, and Testing Library is not declared, so do not add a test dependency or scaffold tests without a specific requirement.
* Remove debug logging and temporary console output from final changes; leave pre-existing unrelated worktree changes untouched.

## Commands

* Install: `npm install` (use the existing `package-lock.json`)
* Development server: `npm start`
* Production build: `npm run build`
* Test: `npm test -- --watchAll=false` (CRA/Jest; there are currently no test files)

## Validation

* Before finishing, run `npm run build` for source and type errors.
* Run the narrowest available test command for changed behavior; currently use `npm test -- --watchAll=false --passWithNoTests`.
* For UI changes, verify the product grid, cart drawer, add/remove actions, badge count, and total calculation in the browser.
