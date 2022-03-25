# Gatsby JS notes

## GraphQL Queries

* Gatsby's dev server has a GraphQL query browser built in, go to `mysite.com/___graphql`
* Query variables are not correct captured when exporting a query. 

   This is correct:

   ```
   export const query = graphql`
     query ($id: String) {     <<<---- query variable defined
       mdx(id: {eq: $id}) {
         frontmatter {
           title
           date(formatString: "MMMM D, YYYY")
         }
         body
       }
     }
   ````

   But instead leaves out the variable declaration:

   ```
   export const query = graphql`
     {         <<<------ No query variable captured
       mdx(id: {eq: $id}) {
         frontmatter {
           title
           date(formatString: "MMMM D, YYYY")
         }
         body
       }
     }
   ```
