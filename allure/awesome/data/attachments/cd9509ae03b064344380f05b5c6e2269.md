# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: catalog/search.spec.ts >> catalog.search: A shopper finds a product by name >> a shopper searches for a product, opens it and sees its name, price and brand
- Location: tests/catalog/search.spec.ts:7:5

# Error details

```
Error: test data setup: 1 product(s) searchable by "qautyhjpipmv"

test data setup: 1 product(s) searchable by "qautyhjpipmv"

expect(received).toBe(expected) // Object.is equality

Expected: 1
Received: 0

Call Log:
- Timeout 30000ms exceeded while waiting on the predicate
```

# Test source

```ts
  93  |         if (res.status() === RETAINED) {
  94  |           // Documented, not a failure: an order references it. The hourly database reset removes it.
  95  |           testInfo.annotations.push({
  96  |             type: 'retained',
  97  |             description: `${label}: referenced by an order (409)`,
  98  |           });
  99  |           logger.info(`cleanup kept ${label}: referenced by an order (HTTP 409)`);
  100 |           continue;
  101 |         }
  102 |         logger.warn(`cleanup refused: ${label}`, { status: res.status(), body: await res.text() });
  103 |       }
  104 |     },
  105 |     { box: true },
  106 |   ],
  107 | 
  108 |   createCustomer: [
  109 |     async ({ playwright, api, adminUsers, cleanup }, use) => {
  110 |       await use(async () => {
  111 |         const customer = await registerCustomer(playwright, api);
  112 |         cleanup.add(`delete customer ${customer.user.id}`, () => adminUsers.remove(customer.user.id));
  113 |         return customer;
  114 |       });
  115 |     },
  116 |     { box: true },
  117 |   ],
  118 | 
  119 |   createBrand: [
  120 |     async ({ catalog, adminCatalog, cleanup }, use) => {
  121 |       await use(async () => {
  122 |         const res = await catalog.createBrand(buildBrand());
  123 |         await expect(res, 'test data setup: create brand').toBeOK();
  124 |         const brand = BrandSchema.parse(await res.json());
  125 |         cleanup.add(`delete brand ${brand.id}`, () => adminCatalog.removeBrand(brand.id));
  126 |         return brand;
  127 |       });
  128 |     },
  129 |     { box: true },
  130 |   ],
  131 | 
  132 |   createCategory: [
  133 |     async ({ catalog, adminCatalog, cleanup }, use) => {
  134 |       await use(async () => {
  135 |         const res = await catalog.createCategory(buildCategory());
  136 |         await expect(res, 'test data setup: create category').toBeOK();
  137 |         const category = CategorySchema.parse(await res.json());
  138 |         cleanup.add(`delete category ${category.id}`, () => adminCatalog.removeCategory(category.id));
  139 |         return category;
  140 |       });
  141 |     },
  142 |     { box: true },
  143 |   ],
  144 | 
  145 |   productImageId: [
  146 |     async ({ catalog }, use) => {
  147 |       const res = await catalog.images();
  148 |       await expect(res, 'test data setup: list product images').toBeOK();
  149 |       const [image] = ImageListSchema.parse(await res.json());
  150 |       if (image === undefined) throw new Error('GET /images returned no images; products cannot be created');
  151 |       await use(image.id);
  152 |     },
  153 |     { box: true },
  154 |   ],
  155 | 
  156 |   createProduct: [
  157 |     async ({ catalog, adminCatalog, createBrand, createCategory, productImageId, cleanup }, use) => {
  158 |       await use(async ({ brand, category, overrides = {} } = {}) => {
  159 |         const productBrand = brand ?? (await createBrand());
  160 |         const productCategory = category ?? (await createCategory());
  161 |         const searchWord = overrides.searchWord ?? searchToken();
  162 |         const input = buildProduct(
  163 |           { brand_id: productBrand.id, category_id: productCategory.id, product_image_id: productImageId },
  164 |           { ...overrides, searchWord },
  165 |         );
  166 |         const res = await catalog.createProduct(input);
  167 |         await expect(res, 'test data setup: create product').toBeOK();
  168 |         const product = ProductSchema.parse(await res.json());
  169 |         // Registered after brand and category, so it is deleted before them (newest first).
  170 |         cleanup.add(`delete product ${product.id}`, () => adminCatalog.removeProduct(product.id));
  171 |         return { product, input, brand: productBrand, category: productCategory, searchWord };
  172 |       });
  173 |     },
  174 |     { box: true },
  175 |   ],
  176 | 
  177 |   searchable: [
  178 |     async ({ catalog }, use) => {
  179 |       await use(async (searchWord, count) => {
  180 |         // Data readiness, not a sleep: in CI the search index can trail a fresh product by a few seconds,
  181 |         // and a test must not search before its own data is findable.
  182 |         await expect
  183 |           .poll(
  184 |             async () => {
  185 |               const res = await catalog.searchProducts(searchWord);
  186 |               return res.ok() ? ProductPageSchema.parse(await res.json()).data.length : -1;
  187 |             },
  188 |             {
  189 |               message: `test data setup: ${String(count)} product(s) searchable by "${searchWord}"`,
  190 |               timeout: 30_000,
  191 |             },
  192 |           )
> 193 |           .toBe(count);
      |            ^ Error: test data setup: 1 product(s) searchable by "qautyhjpipmv"
  194 |       });
  195 |     },
  196 |     { box: true },
  197 |   ],
  198 | 
  199 |   createdProduct: async ({ createProduct, searchable }, use) => {
  200 |     const created = await createProduct();
  201 |     await searchable(created.searchWord, 1);
  202 |     await use(created);
  203 |   },
  204 | 
  205 |   createdCatalogue: async ({ createProduct, searchable }, use) => {
  206 |     const searchWord = searchToken();
  207 |     const [firstPrice, ...otherPrices] = distinctPrices(3);
  208 |     const first = await createProduct({
  209 |       overrides: { searchWord, ...(firstPrice === undefined ? {} : { price: firstPrice }) },
  210 |     });
  211 |     const products = [first];
  212 |     for (const price of otherPrices) {
  213 |       products.push(
  214 |         await createProduct({
  215 |           brand: first.brand,
  216 |           category: first.category,
  217 |           overrides: { searchWord, price },
  218 |         }),
  219 |       );
  220 |     }
  221 |     await searchable(searchWord, products.length);
  222 |     await use({ searchWord, products });
  223 |   },
  224 | 
  225 |   invoicesOf: async ({ apiAs }, use) => {
  226 |     await use(async (customer) => {
  227 |       if (customer === undefined)
  228 |         throw new Error('invoicesOf needs a signed-in customer (test.use({ shopper }))');
  229 |       const orders = new OrdersClient(await apiAs(await customer.session.bearer()));
  230 |       const res = await orders.myInvoices();
  231 |       await expect(res, 'verification: list the customer invoices').toBeOK();
  232 |       return InvoicePageSchema.parse(await res.json()).data;
  233 |     });
  234 |   },
  235 | 
  236 |   invoiceByNumber: async ({ adminOrders }, use) => {
  237 |     await use(async (invoiceNumber) => {
  238 |       const res = await adminOrders.searchInvoices(invoiceNumber);
  239 |       await expect(res, `verification: find invoice ${invoiceNumber}`).toBeOK();
  240 |       const invoice = InvoicePageSchema.parse(await res.json()).data.find(
  241 |         (i) => i.invoice_number === invoiceNumber,
  242 |       );
  243 |       if (invoice === undefined) throw new Error(`verification: no invoice ${invoiceNumber} was recorded`);
  244 |       return invoice;
  245 |     });
  246 |   },
  247 | 
  248 |   registeredAccount: async ({ api, apiAs, adminUsers, cleanup }, use) => {
  249 |     await use(async (credentials) => {
  250 |       // Cleanup first, so the account is removed even when signing in fails.
  251 |       const search = await adminUsers.search(credentials.email);
  252 |       await expect(search, 'verification: look up the registered account').toBeOK();
  253 |       const found = UserPageSchema.parse(await search.json()).data.find((u) => u.email === credentials.email);
  254 |       if (found === undefined)
  255 |         throw new Error(`verification: no account was registered as ${credentials.email}`);
  256 |       cleanup.add(`delete customer ${found.id}`, () => adminUsers.remove(found.id));
  257 | 
  258 |       const login = await new AuthClient(api).login(credentials);
  259 |       await expect(login, 'verification: sign in with the password they chose').toBeOK();
  260 |       const { access_token } = TokenSchema.parse(await login.json());
  261 |       const users = new UsersClient(await apiAs(`Bearer ${access_token}`));
  262 |       const me = await users.me();
  263 |       await expect(me, 'verification: read the stored account').toBeOK();
  264 |       return AccountSchema.parse(await me.json());
  265 |     });
  266 |   },
  267 | });
  268 | 
```