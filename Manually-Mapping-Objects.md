Libraries like AutoMapper can feel like overkill — especially for small projects or when you want full control over the mapping process. 
In this blog, I’ll show you how to manually map objects from one class to another in a simple and easy way.


### Create sample class

        public class User
        {
            public int Id { get; set; }
            public string FullName { get; set; }
            public string Email { get; set; }
        }

### Create the UserDto Class

        public class UserDto
        {
            public string Name { get; set; }
            public string Email { get; set; }
        }

### Create the Mapper Class

        public static class Mapper
        {
            public static UserDto MapToDto(User user)
            {
                return new UserDto
                {
                    Name = user.FullName,
                    Email = user.Email
                };
            }
        }

### Use the Mapper 

        ... omitted for brevity
        var user = new User
        {
            Id = 1,
            FullName = "Osama Haider",
            Email = "osama@example.com"
        };

        UserDto userDto = Mapper.MapToDto(user);

        Console.WriteLine($"Name: {userDto.Name}, Email: {userDto.Email}");
        ... omitted for brevity

### Map a collection 

        ... omitted for brevity
        var user = new User
        {
            Id = 1,
            FullName = "Osama Haider",
            Email = "osama@example.com"
        };

        ICollection<UserDto> userDtoList = user.select(x=> Mapper.MapToDto(x))-ToList();

        Console.WriteLine($"Count = {userDtoList.Count.}");
        ... omitted for brevity