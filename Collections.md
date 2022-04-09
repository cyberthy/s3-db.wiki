
## Create a collection
collections / product.ts
```typescript
import { Collection, field } from '@cyberthy/s3-db';

export type IProduct = {
  id: string;
  name: string;
};

export class Product extends Collection<IProduct> {
  @field()
  id: string;

  @field()
  name: string;
}

```

<br />

## How to use Collections

### create product

product.ts
```typescript
const product = new Product({
  id: 'welcome',
  name: 'this is the name',
});

await product.save();

console.log(product.toJSON());
```

<br />

### List products

```typescript
const product = new Product();
const list = await product.list();

console.log(list);

return list;
```

<br />


### Get a single product

```typescript
const {id} = req.params;
const product = new Product({ id });
const singleProduct = await product.find();

console.log(singleProduct);

return singleProduct;
```

<br />

### Update an existing product

```typescript
const {id} = req.params;
const product = new Product({id})

// this updates the product instance under the hood
await product.find();

// this should include the found product
console.log(product.toJSON())

// update the instance with the data you want to save to the collection
product.set(req.body);

// save the product to the db
await product.save();


// return your product with updated values
return product.toJSON()
```


### Delete a product
```typescript
const { id } = req.params;

// create a new instance of the production collection
const md = new Product({ id });

// run the delete method
// if you run the get product you should find its been removed
await md.delete();
```
