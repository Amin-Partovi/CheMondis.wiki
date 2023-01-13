### Pagination component created based on built-in MU pagination  

`<MuPagination
          count={10}
          className={styles.pagination}
          color="primary"
          onChange={handleChange}
          page={page}
          size="small"
        />`  

it changes the query params and data will be fetched by every page  
count is is given a fixed value because the number of data can not be extracted from the jsonplaceholder apis


