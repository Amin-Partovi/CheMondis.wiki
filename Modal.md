### Modal
### modal component is a window that appears in front of app content  

Modal component is created based on Dialog MU component  

it takes children and three other props as following:  


`interface Props extends PropsWithChildren<any> {
  open: boolean;
  onClose: () => void;
  title?: string;
}
`


