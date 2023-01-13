
### Card is a general component and it is specialized to build Album and Photo Cards
> the interface shows the necessary props  

`interface Props {
  data: AlbumData | PhotoData;  
  user: Partial<UserData>;
  color?: string;
  onClick: (data: AlbumData | PhotoData, userData: Partial<UserData>) => void;
  withAvatar?: boolean;
  imageSrc?: string;
}`


color and withAvatar and imageSrc are optional props because when we use card component as Photo component it does not contain Avatar component and its required data

here Card is used as Album Card:  
[![HYGnMHN.png](https://iili.io/HYGnMHN.png)](https://freeimage.host/)  

` data.map((item: AlbumData) => (
            <Card
              data={item}
              user={usersData[item.userId]?.user}
              color={usersData[item.userId]?.color}
              key={item.id}
              onClick={handleClick}
              withAvatar={true}
            />
          ))`  
here Card is used as Photo Card:  
[![HYGxfEb.png](https://iili.io/HYGxfEb.png)](https://freeimage.host/)  

`data.map((item: PhotoData) => (
          <Card
            data={item}
            onClick={() => handleClick(item)}
            key={item.id}
            user={user}
            imageSrc={item.thumbnailUrl}
          />
        ))`
