# nithin-multidb-cart

**Language:** Java
**Port:** 8080
**Image:** `nithingowdahm87/nithin-multidb:cart-v1.0`

## Multi-DB Support

| Backend  | Use Case              | How to enable                     |
|----------|-----------------------|-----------------------------------|
| DynamoDB | AWS EKS production    | `cart.db.engine: dynamodb`        |
| MongoDB  | Local / kind cluster  | `cart.db.engine: mongodb`         |

Switch engines by editing `src/cart/chart/values.yaml` before deploy.
DynamoDB requires the IAM role attached to the EKS node group to have
`dynamodb:GetItem`, `dynamodb:PutItem`, `dynamodb:DeleteItem` permissions
on table `nithin-multidb-cart`.
