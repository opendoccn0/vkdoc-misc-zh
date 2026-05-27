# `PATCH/PUT /entries/1.json`
```ruby
def update
  respond_to do |format|
    if @entry.update(entry_params)
      format.html { redirect_to @entry, notice: '条目更新成功。' }
      format.json { render :show, status: :ok, location: @entry }
    else
      format.html { render :edit }
      format.json { render json: @entry.errors, status: :unprocessable_entity }
    end
  end
end
```