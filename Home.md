Welcome to the PyTOUGH wiki!
```
    dx=[1,1]
    dz=[1,2]
    dy=[2]
    geo = mulgrid().rectangular(dx, dy, dz)
    inp.grid = t2grid().fromgeo(geo)
    inp.write('flow_dy2.inp')
    
    # below give the same result as dy=[1]
    dx=[1,1]
    dz=[1,2]
    dy=[[1,2,3,4]]
    geo = mulgrid().rectangular(dx, dy, dz)
    inp.grid = t2grid().fromgeo(geo)
    inp.write('flow_dy1234.inp')
    
    
    # This gives a matrix, which is not what i am after.....
    dx=[1,1]
    dz=[1,2]
    dy=[1,2,3,4]
    geo = mulgrid().rectangular(dx, dy, dz)
    inp.grid = t2grid().fromgeo(geo)
    inp.write('flow_dy1234_one_bracket.inp')
    
    
    # below give the same result as dy=[1]
    dx=[1,1]
    dz=[1,2]
    dy=[(1,2,3,4)]
    geo = mulgrid().rectangular(dx, dy, dz)
    inp.grid = t2grid().fromgeo(geo)
    inp.write('flow_dy1234.inp')
    
        # below give the same result as dy=[1]
    dx=[1,1]
    dz=[1,2]
    dy=[{1,2,3,4}]
    geo = mulgrid().rectangular(dx, dy, dz)
    inp.grid = t2grid().fromgeo(geo)
    inp.write('flow_dy1234.inp')
```