```
dupes = []
all_asset_ids = []
Brand.find_by(slug: "inman").brandfolder.assets.search(query: "#luxury").limit(100000).all.each do |asset|
  all_assets << asset.name
end

Brand.find_by(slug: "inman").brandfolder.assets.search(query: "#luxury").limit(100000).all.each do |asset|
  if all_assets.count(asset.name) > 1
    dupes << asset.id
    Brand.find_by(slug: "inman").brandfolder.assets.search(query: "#luxury")
  end
end
```

```
dupes.last(dupes.count/2).each do |id|
  if AssetPermission.where(asset_id: id).count == 2
    AssetPermission.where(asset_id: id).last.destroy
  end
end
```