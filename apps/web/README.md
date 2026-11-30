# apps/web — public website (Next.js, server-rendered for Google)
Phase 3. Pages: home, search + filters, product page, reservation, store pages, 17 languages (Arabic right-to-left).
Moves here from demo: demo/src/pages/{Home,Search,Product,Reservation}.tsx, components/{SearchBar,ProductCard,PriceTag,CategorySidebar,LangSwitcher}.
Inside (when built): app/[locale]/ (routes), features/<feature>/ (UI per feature), lib/ (data loading only, no business rules).
