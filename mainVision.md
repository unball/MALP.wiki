# Funções

## detectarCamisa (component_mask)

### Argumentos

- component_mask: uma máscara de componente (TODO: Adicionar tipo ou exemplo)

### Funcionamento

```
mainContours,_ = cv2.findContours(component_mask, cv2.RETR_TREE, cv2.mainContours = [countor for countor in mainContours if 
```
findCountors: first one is source image, second is contour retrieval mode, third is contour approximation method


```
cv2.contourArea(countor)>=self.__model.min_external_area_contour]
countMainContours = len(mainContours)
    
    # Contorno pequeno
    if countMainContours == 0:
      return None
      
    mainContour = max(mainContours, key=cv2.contourArea)
    
    # Encontra o menor retângulo que se inscreve no contorno
    rectangle = cv2.minAreaRect(mainContour)
    
    # Calcula a posição e ângulo parcial da camisa com base no retângulo
    center = rectangle[0]
    centerMeters = pixel2meters(self._world, center, component_mask.shape)
    angle = rectangle[-1]

    print('detectarCamisa', 'center', center, 'centerMeters', centerMeters)
    return center, centerMeters, angle, mainContours
```