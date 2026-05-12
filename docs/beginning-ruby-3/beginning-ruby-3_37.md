# POST /entries.json
```ruby
def create
  @entry = Entry.new(entry_params)
  respond_to do |format|
    if @entry.save
      format.html { redirect_to @entry, notice: '条目创建成功。' }
      format.json { render :show, status: :created, location: @entry }
    else
      format.html { render :new }
      format.json { render json: @entry.errors, status: :unprocessable_entity }
    end
  end
end
```

