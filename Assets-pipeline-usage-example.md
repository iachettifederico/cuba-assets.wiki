    Cuba.define do
      on root do
        render('welcome')
      end

      on 'assets/:path' do |path|
       res.write asset(path)
      end
    end